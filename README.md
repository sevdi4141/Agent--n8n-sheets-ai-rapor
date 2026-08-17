# n8n Sheets AI Rapor Ajanı

Google Sheets'teki verileri her gün AI ile analiz edip rapor olarak mail atan bir n8n workflow'u.

## Ne yapar?

- Her sabah 09:00'da otomatik çalışır
- Google Sheets'ten verileri okur
- AI ajanı verileri analiz eder, kolonları kendi seçer
- Sonucu rapor formatında Gmail üzerinden gönderir
- Hafıza (Simple Memory) sayesinde önceki çalışmayla farkı karşılaştırır

## Kullanılan node'lar

| Node | Görevi |
|---|---|
| Schedule Trigger | Her gün 09:00'da tetikler |
| AI Agent | Analizi yapar, tool'ları yönetir |
| Google Gemini Chat Model | Dil modeli |
| Simple Memory | Önceki çalışmayı hatırlar |
| Google Sheets Tool | Veriyi çeker |
| Gmail Tool | Raporu gönderir |

## Kurulum

1. `workflow.json` dosyasını indirin
2. n8n'de **Workflows → Import from File** ile içe aktarın
3. Kimlik bilgilerinizi bağlayın:
   - Google Gemini API
   - Google Sheets (OAuth2)
   - Gmail (OAuth2)
4. `YOUR_GOOGLE_SHEET_ID` yerine kendi tablonuzu seçin
5. `YOUR_EMAIL@example.com` yerine kendi mailinizi yazın
6. Schedule Trigger'daki saati kendinize göre ayarlayın
7. Workflow'u **Publish** edin

## Gereksinimler

- n8n hesabı (Cloud veya self-hosted)
- Google hesabı (Sheets + Gmail erişimi)
- Google Gemini API anahtarı

## Not

Bu depoda hiçbir API anahtarı, kimlik bilgisi veya kişisel veri bulunmaz.
