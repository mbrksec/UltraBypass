🚀 UltraBypass: Advanced Web Access Control Research Tool

UltraBypass, modern web uygulamalarındaki erişim kontrol mekanizmalarını (WAF, RBAC, ABAC) test etmek ve potansiyel yetkilendirme zafiyetlerini (403 Forbidden, 401 Unauthorized) tespit etmek için geliştirilmiş, yüksek performanslı bir Go (Golang) framework'üdür.

🌟 Neden UltraBypass?

Sıradan bypass araçlarının aksine UltraBypass, çok katmanlı bir analiz motoru kullanır. Sadece header manipülasyonu yapmakla kalmaz, aynı zamanda hedef sunucunun davranışlarını (Response Time, Content-Length) analiz ederek "False Positive" sonuçları minimize eder.

🛠️ Temel Özellikler

Multi-Vector Header Fuzzing: X-Forwarded-For, X-Real-IP, X-Original-URL ve X-Custom-IP-Authorization gibi 20'den fazla kritik header kombinasyonunu otomatik test eder.

HTTP Verb Tampering: Hedef endpoint üzerinde GET, POST, HEAD, TRACE, TRACK ve DEBUG gibi standart dışı metotların etkisini ölçer.

Path Obfuscation: URL yapısındaki /./, //, ..;/ gibi karakter varyasyonlarını kullanarak dizin erişim kontrollerini (Path Traversal) zorlar.

Concurrent Execution: Go'nun goroutine mimarisi sayesinde binlerce isteği saniyeler içinde, sunucu kaynaklarını tüketmeden gerçekleştirir.

Smart Reporting: Başarılı bypass denemelerini, dönen HTTP statü kodları ve response boyutlarıyla birlikte terminalde kategorize eder.

⚙️ Teknik Detaylar

Dil: Go (Golang).

Kategori: Web Application Security / Pentesting Tools.

🚀 Kurulum ve Kullanım

# Depoyu klonlayın
git clone https://github.com/mbrksec/UltraBypass.git

# Proje dizinine girin

cd UltraBypass

# Bağımlılıkları çözümleyin ve derleyin

go mod init ultrabypass
go build -o ultrabypass main.go

# Çalıştırın

./ultrabypass -u https://target-web.com/admin

⚖️ Yasal Uyarı

Bu araç tamamen etik hackerlık ve güvenlik araştırmaları amacıyla geliştirilmiştir. Kullanıcı, aracı kullanırken hedef sistemlerin sahibi olmalı veya açık rıza almalıdır. İzinsiz kullanım yerel ve uluslararası yasalara aykırıdır.