# Güzellik Merkezi Randevu Otomasyon Sistemi

WhatsApp üzerinden çalışan, AI destekli randevu yönetim sistemi. n8n workflow'ları + Postgres + Google Calendar mimarisi. Template/paket olarak güzellik merkezlerine satılacak.

**n8n Instance:** `https://z7x4yph2.rpcld.co/`
**Timezone:** Europe/Istanbul
**Dil:** Türkçe

---

## Mimari Kurallar (Değişmez)

### Source of Truth: Dual-Source Conservative
- Postgres ve Google Calendar **paralel** sorgulanır
- Herhangi birinde dolu görünen slot → **DOLU** sayılır (conservative)
- Randevu oluşturulurken **ikisine de** yazılır
- Çakışma durumunda slot kullanılamaz, istisna yok

### Agent Stratejisi: Hybrid
- **Kritik aksiyonlar deterministic:** Randevu oluştur/iptal/değiştir → onay adımı, LLM karar vermez
- **Sohbet/öneri akıllı:** Doğal dil anlama, slot önerisi, yönlendirme → LLM serbest
- Kritik aksiyon = veri değiştiren her işlem

### Hata Yönetimi: Fail-Stop
- Google Calendar API fail → işlem durur, müşteriye "tekrar deneyin" mesajı
- Postgres fail → işlem durur
- Retry queue yok, eventual consistency yok
- Kirli input (örn: "yarın öğleden sonra") → AI müsait slot alternatifleri sunar

### Workflow Yapısı: Modüler Sub-Workflow
- Her temel işlem ayrı sub-workflow olarak kalır
- Ana chatbot workflow tool olarak çağırır
- Eski/deneme versiyonları silinir, her fonksiyon için tek workflow
- Yeni özellik = yeni sub-workflow (ana workflow'a dokunma)

---

## v1 Scope (MVP)

### Dahil
- Randevu oluşturma (slot kontrolü ile)
- Randevu iptal etme (Calendar + DB sync)
- Randevu değiştirme (conflict kontrolü ile)
- Randevu sorgulama (telefon ile)
- Müsait slot hesaplama (hizmet süresine göre dinamik)
- Personel seçimi (müşteri istediği personeli seçebilir)
- Config-driven çalışma saatleri (işletmeye göre)
- Hizmet listesi (fiyat + süre)
- İşletme bilgileri (adres, saat, SSS)
- WhatsApp mesajlaşma (gelen + giden)

### Hariç (v2+)
- Kampanya / promosyon sistemi
- Sadakat puanı
- Upsell / cross-sell önerileri
- Online ödeme / depozito
- Multi-tenant (tek instance, çoklu işletme)
- Hatırlatma bildirimleri (randevu öncesi SMS/WhatsApp)
- Çoklu dil desteği

---

## Workflow Haritası

| Workflow | Görev | Tetiklenme |
|----------|-------|------------|
| **Ana Chatbot** | WhatsApp mesaj al → AI agent → yanıt gönder | WhatsApp webhook |
| **create_appointment** | Randevu oluştur (Postgres + Calendar) | Tool call |
| **cancel_appointment** | Randevu iptal et (Postgres + Calendar) | Tool call |
| **reschedule_appointment** | Randevu değiştir (conflict check + update) | Tool call |
| **get_patient_appointments** | Telefon ile randevu sorgula | Tool call |
| **check_available_slots** | Müsait slot hesapla (dual-source merge) | Tool call |

### Sub-Workflow Kuralı
- Her sub-workflow `Execute Workflow Trigger` ile başlar
- Input: gerekli parametreler (phone, date, time, service_id, staff_id)
- Output: standart response objesi `{ success: boolean, message: string, data?: object }`
- Hata durumunda da aynı format, `success: false` ile

---

## Veritabanı (Postgres)

### Mevcut Tablolar
```
patients (id, full_name, phone)
appointments (id, patient_id, appointment_date, appointment_time, appointment_end_time, status, calendar_event_id, staff_id, resource_id, service_id)
services (id, name, duration_min, price, is_active)
customers (id, phone, full_name)
```

### Eklenmesi Gereken Tablolar
```
staff (id, name, is_active, calendar_id)
  → Personel listesi, her personelin Google Calendar ID'si

business_config (key, value)
  → Çalışma saatleri, slot süresi, işletme adı, adres vb.
  → Örnek key'ler: working_hours_monday, working_hours_sunday, slot_duration_min, business_name, business_address
```

### Slot Hesaplama Kuralları
- Slot süresi **hizmetin `duration_min` değerine göre** dinamik hesaplanır
- 45dk hizmet → 45dk blok (30dk sabit değil)
- Çalışma saatleri `business_config` tablosundan okunur
- Personel seçildiyse sadece o personelin takvimi kontrol edilir
- Hem Postgres `appointments` hem Google Calendar events merge edilir
- Herhangi birinde çakışma → slot DOLU

---

## AI Agent Kuralları

### System Prompt Prensipleri
- Türkçe, samimi ama profesyonel ton
- Güzellik merkezi asistanı rolünde
- v1'de sadece randevu işlemleri yapabilir (upsell/kampanya yok)
- Belirsiz tarih/saat girişlerinde müsait slot alternatifleri sun
- Kritik aksiyonlardan önce onay al ("X tarihinde Y saatinde randevu oluşturuyorum, onaylıyor musunuz?")

### Multi-Appointment
- Müşteri birden fazla hizmet isterse **tek tek** işle
- Önce birinci randevuyu tamamla, sonra ikinciye geç
- Paralel oluşturma yok

### Kimlik Doğrulama
- WhatsApp numarası birincil tanımlayıcı
- İlk randevuda ad-soyad sorulur ve kaydedilir
- Sonraki işlemlerde telefon + ad-soyad eşleşmesi yeterli
- OTP / doğrulama kodu gerekmiyor

---

## Template Satış: Yeni İşletme Kurulumu

### 1. n8n Hazırlık
- [ ] Workflow'ları import et
- [ ] Credential'ları oluştur (Postgres, Google Calendar OAuth2, OpenAI, WhatsApp)
- [ ] Environment variable'ları ayarla (WHATSAPP_PHONE_NUMBER_ID, WHATSAPP_TOKEN)

### 2. Veritabanı
- [ ] Postgres tabloları oluştur (patients, appointments, services, staff, business_config)
- [ ] `business_config` tablosuna çalışma saatleri gir
- [ ] `services` tablosuna hizmetleri gir (ad, süre, fiyat)
- [ ] `staff` tablosuna personeli gir

### 3. Google Calendar
- [ ] İşletme için Google Calendar oluştur (veya mevcut olanı bağla)
- [ ] Personel bazlı takvim kullanılacaksa her personel için ayrı takvim
- [ ] OAuth2 credential'ını bağla

### 4. WhatsApp
- [ ] Meta Business hesabı oluştur
- [ ] WhatsApp Business API erişimi al
- [ ] Webhook URL'i ayarla (n8n webhook endpoint)
- [ ] Test mesajı gönder

### 5. Özelleştirme
- [ ] System prompt'ta işletme adını ve tonunu güncelle
- [ ] Çalışma saatlerini `business_config`'e yaz
- [ ] Hizmet listesini `services`'e yaz
- [ ] Personel listesini `staff`'a yaz

### 6. Test
- [ ] WhatsApp'tan randevu oluştur
- [ ] Randevu sorgula
- [ ] Randevu iptal et
- [ ] Randevu değiştir
- [ ] Dolu slot'a randevu dene (red beklenir)
- [ ] Personel seçerek randevu oluştur

---

## Demo Senaryosu (Soğuk Satış)

### Akış (WhatsApp'tan canlı gösterim)

1. **Giriş:** "Merhaba, saç kesimi için randevu almak istiyorum"
   → Bot hizmetleri listeler, tarih/saat sorar

2. **Akıllı Öneri:** "Yarın öğleden sonra müsait misiniz?"
   → Bot müsait saatleri listeler (wow: doğal dili anlıyor)

3. **Personel Seçimi:** "Ayşe hanımdan istiyorum"
   → Bot Ayşe'nin müsait saatlerini gösterir

4. **Onay:** Bot onay sorar → müşteri onaylar → randevu oluşur
   → Google Calendar'da anında görünür (wow: canlı sync)

5. **Sorgulama:** "Randevularımı göster"
   → Bot aktif randevuları listeler

6. **İptal/Değiştirme:** "Randevumu iptal et" veya "Saatimi değiştir"
   → Bot işlemi yapar, Calendar güncellenir

### Wow Noktaları
- Doğal Türkçe anlıyor ("yarın öğleden sonra" → gerçek saatler)
- Google Calendar'da anında görünüyor
- Personel seçimi çalışıyor
- İptal/değişiklik tek mesajla oluyor

---

## Teknik Notlar

### Telefon Normalizasyonu
- Gelen numara her zaman `+90` formatına normalize edilir
- `05xx` → `+905xx`, `905xx` → `+905xx`

### Tarih/Saat Formatı
- Tarih: `YYYY-MM-DD` (ISO)
- Saat: `HH:MM` (24 saat)
- Timezone: `Europe/Istanbul`

### Google Calendar Event Formatı
- Summary: `[Hizmet Adı] - [Müşteri Adı]`
- Description: telefon, hizmet detayı
- Calendar ID: işletmeye göre değişir (credential'dan)

### WhatsApp API
- Facebook Graph API v21.0
- Webhook: POST `/whatsapp-incoming`
- Giden mesaj: text formatı (template message değil)

---

## Dosya Yapısı

```
.
├── CLAUDE.md              ← bu dosya
├── .mcp.json              ← MCP server config (n8n-mcp)
└── .claude/
    └── settings.local.json ← n8n instance URL ve API config
```

Workflow'lar n8n instance'ında yaşar, lokal dosya olarak tutulmaz. Yönetim `n8n-mcp` tool'ları ile yapılır.

---

## MCP Tool Kullanımı

n8n workflow'larını yönetmek için `n8n-mcp` MCP server'ı kullanılır:

| Tool | Kullanım |
|------|----------|
| `n8n_list_workflows` | Tüm workflow'ları listele |
| `n8n_get_workflow` | Tek workflow detayı |
| `n8n_create_workflow` | Yeni workflow oluştur |
| `n8n_update_full_workflow` | Workflow'u tamamen güncelle |
| `n8n_update_partial_workflow` | Kısmi güncelleme (ad, aktiflik) |
| `n8n_delete_workflow` | Workflow sil |
| `n8n_test_workflow` | Workflow'u test et |
| `n8n_validate_workflow` | Workflow'u validate et |
| `search_nodes` | Kullanılabilir node'ları ara |
| `get_node` | Node detayı ve config bilgisi |
