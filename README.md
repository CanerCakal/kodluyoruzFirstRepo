# Kodluyoruz İlk Repo
Bu örnek [Kodluyoruz](https://www.kodluyoruz.org) Front-End eğitimi içindir ama ben genel olarak oradan aldığım eğitim sonunda öğrendiklerimi sizlere aktarmak istiyorum. Genel olarak Git, GitHub Kullanımı ve MarkDown kullanımı ile ilgili kendimi geliştirmeye çalıştım. Yanlışım varsa şimdiden özür diliyorum düzeltmeyi unutmayınn.

Öncelikle GitHub'ta bir repo oluşturuyoruz. Oluşturduğumuz repo aslında nereye depolanacağını belirliyor gibi düşünebiliriz. Daha sonra bu reponun linkini yeşil Code yazılı yerden alıyoruz ki klonlama işlemini yapalım. VS Code geçtiğimizde terminali açıyoruz ve aşağıdaki kodu çalıştırıyoruz.

```zsh
git clone https://github.com/CanerCakal/kodluyoruzFirstRepo.git
```
Artık otomatik olarak repomuzu locale çekmiş olduk. Ben macOS ortamını kullandığım için farklılıklar olabilir ama genel olarak işlem mantıkları aynıdır. Sonrasında Source Control bölümünden dosyamızı eklememiz gerekiyor. Zaten klonladığımız için orada gözükecektir.

![](<Ekran Resmi 2026-01-18 21.54.35.png>)

Yanda bu dosyaları görmeniz gerekir. index.html dosyasını işaretli yerden ekliyoruz.

```zsh
git init
```
Yukarıdaki komutla bulunduğumuz dizini takibe alıyoruz. Arka planda gizli bir .git klasörü oluşturur ve takibe almaya hazırlar.


```zsh
git config --global user.name "Caner CAKAL"
git config --global user.email "canercakalofficial@gmail.com"
```
Burası ilk defa kullanmanız durumunda karşınıza çıkar. Aslında localde bu işlemlerin kim tarafından yapıldığının bilinmesine yardımcı olur.

```zsh
git add .
git add index.html
```
Burada farklı kullanımlar vardır. Bana sorarsanız burda devreye .gitignore kullanımı giriyor. Bu kullanım takip edilmesini istemediğimiz dosyaları belirtmemize yarar. Büyük projelerde mantıklı ama 2. kullanımla tek tek ekleyebiliriz. İstenmeyen dosyaların eklenmesi için projenin diline göre araştırma yapmanız kritiktir. Stage ortam burasıdır.


```zsh
git commit -m "First Commit"
```
Bu komutla hazırlanan yani stage ortamda olan dosyayı yorumlamış oluruz ve takibe alınır. Locale repo burasıdır.


```zsh
git status
```
Hangi dosyaların takip edilip edilmediği burda görülür.


```zsh
git log
```
Kimin hangi dosyayı ne zaman snapshot aldığını gösterir. Bu sayede hata en aza indirilmiş olur.

```zsh
git branch Caner
```
Projenize yeni bir branch yani dal eklemenizi sağlar. Bu sayede deneme yapmak daha risksiz olur. Veya takım olarak çalışıyorsanız diğer kişinin farklı bir kod parçası üstünde çalışmasını sağlayabilirsiniz.


```zsh
git checkout
```
Brancler arasında geçiş yapmanızı sağlar.

```zsh
git push
```
Bu komutla local reponuzun GitHub'a yollamanızı sağlar.


```zsh
git diff
```
Commitlerin arasındaki farkları gösterir. Nelerin değiştiğini burada görebilirsiniz.

# Örnek Görseller
![alt text](<Ekran Resmi 2026-01-18 22.14.11.png>)
*Burada genel dosyalar görünüyor. "M" Modified yani takip edildiğini bildirir. "U" ise Untracked yani takip edilmediğini gösterir.*

![alt text](<Ekran Resmi 2026-01-18 22.19.42.png>)
*Bu görselde README dosyasının ilk başta snapshot'ını almıştım. Üzerinde yaptığım değişiklikleri net olarak burda gösteriyor.*

![alt text](<Ekran Resmi 2026-01-18 22.19.51.png>)
*Burada da aynı şekilde index.hmtl dosyasına ilk başta bir şeyler yazıp sonrasında snapshot almıştım. Daha sonra üstüne ekleme yaptığımda yine net bir şekilde görülüyor.*

# Genel Değerlendirme 
Sonuç olarak başlangıç için buradaki şeyler bir proje yaparken kayıt altına almayı ve sonrasında GitHub'a yönlendirmek için yeterlidir. Tabii ki daha bir çok kaynak mevcut

---
### Sosyal Medya Linklerim
--> [GitHub](https://github.com/CanerCakal)

--> [LinkedIn](https://www.linkedin.com/in/caner-çakal-674578351/)

# Kaynakça
- https://academy.patika.dev/courses/git/git-bash-ile-git-temel-komutlari

- https://education.github.com/git-cheat-sheet-education.pdf
- https://github.com/Kodluyoruz/taskforce/blob/main/git/odev1/ornekreadme.md?plain=1