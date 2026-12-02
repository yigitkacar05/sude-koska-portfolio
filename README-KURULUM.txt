SUDE KOSKA V3 – Yönetim paneli kurulumu

1. ZIP dosyasını aç. GitHub üzerinde main dalı olan özel bir repository oluştur (ör. sude-koska-portfolio). Bu klasörün içeriğini (site klasörü, content.json, build.mjs, cms-template.yml, netlify.toml) repository köküne yükle.
2. Mevcut Netlify projesine gir; Project configuration > Developer settings > Continuous deployment üzerinden GitHub repository bağla. Branch main, Build command node build.mjs, Publish directory dist. Bu ayarlar netlify.toml içinde hazır. GitHub repository adresi normalde otomatik algılanır. Gerekirse Netlify build environment variables bölümünde CMS_REPO değişkenini kullanıcıadı/repositoryadı olarak ayarla.
3. https://github.com/settings/developers adresinde OAuth Apps > New OAuth App. Application name: Sude Koska Portfolio. Homepage URL: https://stirring-macaron-0e9965.netlify.app. Authorization callback URL: https://api.netlify.com/auth/done. Client ID ve Client Secret oluştur. Secret'ı kimseyle paylaşma; repo veya HTML içine koyma.
4. Netlify Project configuration > Security > OAuth > Authentication providers > Install provider > GitHub. ID ve Secret'ı gir.
5. Sude GitHub repository sahibi değilse Settings > Collaborators bölümünden kendi GitHub hesabını Write yetkisiyle davet et. Daveti kabul etsin.
6. Deploy tamamlanınca https://stirring-macaron-0e9965.netlify.app/admin/ adresinden GitHub ile giriş yap. Portföy yönetimi > Site ve eserler. Düzenle, Publish/Yayınla. Netlify otomatik yeni deploy başlatır.

Not: Bu paket yalnızca ZIP sürükle-bırak ile canlı yönetim paneli haline gelmez; GitHub ve OAuth bağlantıları gereklidir. İlk eser kapak olarak gösterilir. İsimler ve metinler her dil için ayrı düzenlenir. Yeni eserlerde mümkünse web için küçültülmüş JPG/WEBP (1–2 MB altında) kullan. GitHub geçmişi eski içerikleri saklar. Giriş ve yayınlama işlemi hesap bağlantısı sonrası canlı test edilmelidir.
