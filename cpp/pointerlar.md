Markdown
# C++ Pointerlar (İşaretçiler)

## Nerede karşılaştım?
C++ programlama dersinde ve bellek yönetimi konularına çalışırken değişkenlerin bellek adreslerine doğrudan erişmek için pointerlarla karşılaştım.

## Ne öğrendim?
Pointer, bir değerin kendisini değil, o değerin bellekte tutulduğu adresi saklayan değişkendir. `&` operatörü adresi verir, `*` operatörü o adresteki değere ulaşmamızı sağlar.

## Örnek
```cpp
#include <iostream>
using namespace std;

int main() {
    int sayi = 42;
    int* ptr = &sayi;

    cout << "Deger: " << sayi << endl;
    cout << "Adres: " << ptr << endl;
    cout << "Pointer uzerinden deger: " << *ptr << endl;
    return 0;
}

##Kaynak Kodlama Vakti - C++ Pointer (İşaretçi) Nedir?
