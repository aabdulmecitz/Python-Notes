# Python for C/C++ Developers: Under the Hood 🐍 ⚙️

Bu doküman, C ve C++ ile bellek yönetimi, pointer'lar, derleme süreçleri ve donanım seviyesi optimizasyonlara aşina olan geliştiriciler için Python'ın mimarisini ve çalışma mantığını açıklamak üzere hazırlanmıştır.

---

## 1. Bellek Yönetimi: Değişkenler ve Referanslar

C/C++'ta değişkenler bellek adresleri için birer takma addır. Python'da ise değişkenler sadece nesnelere yapıştırılan **etiketlerdir** (Referanslar).

* **C++:** `int x = 5;` (Bellekte 4 byte'lık bir alan ayrılır ve içine 5 yazılır).
* **Python:** `x = 5` (Bellekte karmaşık bir `PyObject` C struct'ı oluşturulur. `x` sadece buna işaret eden bir isimdir).

### Çöp Toplayıcı (Garbage Collector)
Python'da `malloc()` ve `free()` veya `new` ve `delete` yoktur. Bellek, **Referans Sayımı (Reference Counting)** ile yönetilir.

```python
x = 5       # 5 objesinin ref sayısı: 1
y = x       # 5 objesinin ref sayısı: 2
x = "dalga" # 5'in ref sayısı 1'e düşer. Yeni bir string objesi yaratılır.
del y       # 5'in ref sayısı 0 olur. Garbage Collector belleği (RAM) iade eder.
Not: del komutu nesneyi silmez, etiketi siler. Nesne sahipsiz kalırsa sistem onu temizler.

Equality (==) vs Identity (is)
C++'taki pointer adresi karşılaştırması Python'da is ile yapılır.

Python
a = [1, 2, 3]
b = [1, 2, 3]

print(a == b) # True  (Değerler aynı mı? - Value Check)
print(a is b) # False (Adresler aynı mı? - Pointer Check)
2. Derleme Süreci: PVM ve Bytecode
Python yorumlanan (interpreted) bir dil olarak bilinse de, aslında melezdir (hybrid). Kod, doğrudan işlemciye (Machine Code) değil, bir sanal makineye derlenir.

Bytecode: Kod çalıştırıldığında (__pycache__ klasörü içinde) .pyc dosyaları oluşur. Bu, insan okuyamaz ama donanım da anlayamaz; sadece PVM içindir.

PVM (Python Virtual Machine): Bu sanal makine, Bytecode'u satır satır okur ve çalışma zamanında (runtime) C fonksiyonlarını çağırarak işletim sistemine iletir.

İşlemci register'larına veya RAM'deki saf bit'lere doğrudan erişemezsiniz çünkü aranızda devasa bir PVM katmanı vardır.

3. Concurrency: GIL (Global Interpreter Lock)
C++'ta gerçek "multithreading" yaparak işlemcinin tüm çekirdeklerini %100 kullanabilirsiniz. Python'da ise GIL (Global Interpreter Lock) denilen bir kilit vardır.

Kaç tane thread açarsanız açın, Python aynı anda sadece bir thread'in çalışmasına izin verir.

Sebep: Python'ın bellek yönetimi (Reference Counting) "thread-safe" değildir. Aynı anda iki thread bir objenin referans sayısını değiştirmeye kalkarsa sistem çöker.

Çözüm: Gerçek CPU paralelliği için threading modülü değil, multiprocessing modülü kullanılır (Her işlem kendi PVM'ini ve belleğini başlatır).

4. Performans ve Bellek Düzeni: Neden C Eklentileri?
Normal bir Python listesi ([1, 2, 3]), C'deki standart bir dizi (array) gibi bellekte yan yana durmaz. Aslında bir pointer dizisidir.

Python Listesi: İşlemci bu listeyi okurken bellekte sürekli sekme yapar. Bu durum Cache Miss (Önbellek ıskalaması) yaratır ve performansı öldürür.

NumPy Dizisi (Array): C altyapısını kullanır. Veriler bellekte bitişik (contiguous) tutulur ve PyObject yükü yoktur.

SIMD (Vektörizasyon) Optimizasyonu
NumPy gibi C-tabanlı kütüphaneler, Python'ın yavaş for döngülerini atlayarak işlemcinin SIMD (Single Instruction, Multiple Data) özelliklerini kullanır.

Python
import numpy as np

# YAVAŞ: Python içi döngü (Her adımda PVM çalışır, tip kontrolü yapılır)
kareler = [x**2 for x in range(1000000)]

# HIZLI: C seviyesinde vektörel çarpım (SIMD ile donanımsal hızlanma)
arr = np.arange(1000000)
kareler = arr ** 2 
5. Dağıtım: Binary / Executable Üretmek
Python kodunu C++'taki gibi yerel (native) bir executable dosyaya dönüştürmenin yolları:

PyInstaller (Paketleyici / Bundler)
Nasıl Çalışır: Kodu derlemez. PVM'i (python.exe veya Linux yorumlayıcısını), bytecode'u ve .so/.dll bağımlılıklarını tek bir dosyaya sıkıştırır. (Self-extracting archive).

Dezavantaj: Dosya boyutu büyüktür (15MB+) ve bytecode tersine mühendislikle kolayca elde edilebilir.

Nuitka (Gerçek Derleyici / Transpiler)
Nasıl Çalışır: Python kodunu C'ye çevirir, ardından sisteminizdeki C derleyicisini (gcc, clang) kullanarak gerçek bir makine kodu (ELF veya EXE) üretir.

Avantaj: Kod hızlanır, boyut optimize edilir ve tersine mühendislik C/C++ seviyesinde zorlaşır.

Çapraz Derleme (Cross-Compilation) Uyarısı
Linux için çalıştırılabilir dosya üretiyorsanız, işlemi hedefteki en eski Linux dağıtımında (veya Docker içinde) yapın. Aksi takdirde, yeni sürüm bir glibc ile derlenen dosya eski sunucularda glibc version not found hatası verecektir.

6. Sık Yapılan Hatalar: Mutable Defaults Tuzakları
Bir C++ geliştiricisinin Python'da yaşayacağı en yaygın mantık hatasıdır. Fonksiyon tanımlarken verilen varsayılan liste (veya sözlük), fonksiyon her çağrıldığında yeniden oluşturulmaz; C'deki static değişkenler gibi davranır.

Python
# YANLIŞ KULLANIM (Bellekte tek bir liste tutulur)
def eleman_ekle(deger, liste=[]):
    liste.append(deger)
    return liste

print(eleman_ekle(1)) # [1]
print(eleman_ekle(2)) # [1, 2] -> Liste sıfırlanmadı!

# DOĞRU KULLANIM
def eleman_ekle_guvenli(deger, liste=None):
    if liste is None:
        liste = []
    liste.append(deger)
    return liste
7. Özet Sözlük: C/C++ -> Python
C / C++ Konsepti	Python Karşılığı
int x = 5;	x = 5 (Object heap'te oluşur, x ona referans verir)
malloc() / free()	Yok (Garbage Collector otomatik yönetir)
a == b (Pointer Check)	a is b (Identity Check)
*a == *b (Value Check)	a == b (Equality Check)
std::vector	list (Pointer dizisi) veya numpy.array (C tarzı bitişik dizi)
static değişken (fonksiyonda)	Mutable default arguments (def func(arg=[]))
gcc main.cpp -o main	python -m nuitka --onefile main.py
printf("%p", &x)	id(x) (CPython'da nesnenin bellek adresini döndürür)
