# <h1 align="center">Laporan Praktikum Modul 13 - Multi Linked List</h1>
<p align="center">Ignatius Steven Manurung - 109082500089</p>

## Dasar Teori
Multi Linked List merupakan sekumpulan list berbeda yang saling terhubung satu sama lain, di mana setiap elemen di dalamnya dapat membentuk list tersendiri. Struktur ini umumnya terbagi menjadi dua peran, yaitu list induk sebagai penyimpan data utama dan list anak yang terhubung pada masing-masing elemen induk. Dalam operasinya, penambahan maupun penghapusan elemen anak mengharuskan pencarian elemen induknya terlebih dahulu. Sementara itu, jika suatu elemen induk dihapus, maka seluruh elemen anak yang bernaung di bawah induk tersebut juga harus ikut dihapus agar tidak terjadi kebocoran memori.   

Selain struktur induk-anak, terdapat pula Circular Linked List yang digunakan pada latihan modul ini. Circular Linked List adalah variasi linked list di mana pointer next pada elemen terakhir tidak menunjuk ke nilai kosong (Nil), melainkan menunjuk kembali ke elemen pertama (First). Bentuk melingkar ini memungkinkan penelusuran data dilakukan secara berputar dari elemen mana saja tanpa menemui ujung list.  

## Unguided 

### 2. Perhatikan program 46 multilist.h, buat multilist.cpp untuk implementasi semua fungsi pada multilist.h. Buat main.cpp untuk pemanggilan fungsi-fungsi tersebut.

```C++
//multilist.h
#ifndef MULTILIST_H_INCLUDED
#define MULTILIST_H_INCLUDED

#include <iostream>
using namespace std;

#define Nil NULL
typedef bool boolean;
typedef int infotypeanak;
typedef int infotypeinduk;
typedef struct elemen_list_induk *address;
typedef struct elemen_list_anak *address_anak;

struct elemen_list_anak {
    infotypeanak info;
    address_anak next;
    address_anak prev;
};

struct listanak {
    address_anak first;
    address_anak last;
};

struct elemen_list_induk {
    infotypeinduk info;
    listanak lanak;
    address next;
    address prev;
};

struct listinduk {
    address first;
    address last;
};

boolean ListEmpty(listinduk L);
boolean ListEmptyAnak(listanak L);

void CreateList(listinduk &L);
void CreateListAnak(listanak &L);

address alokasi(infotypeinduk P);
address_anak alokasiAnak(infotypeanak P);
void dealokasi(address P);
void dealokasiAnak(address_anak P);

address findElm(listinduk L, infotypeinduk X);
address_anak findElm(listanak Lanak, infotypeanak X);
boolean fFindElm(listinduk L, address P);
boolean fFindElmanak(listanak Lanak, address_anak P);
address findBefore(listinduk L, address P);
address_anak findBeforeAnak(listanak Lanak, infotypeinduk X, address_anak P);

void insertFirst(listinduk &L, address P);
void insertAfter(listinduk &L, address P, address Prec);
void insertLast(listinduk &L, address P);
void insertFirstAnak(listanak &L, address_anak P);
void insertAfterAnak(listanak &L, address_anak P, address_anak Prec);
void insertLastAnak(listanak &L, address_anak P);

void delFirst(listinduk &L, address &P);
void delLast(listinduk &L, address &P);
void delAfter(listinduk &L, address &P, address Prec);
void delp(listinduk &L, infotypeinduk X);
void delFirstAnak(listanak &L, address_anak &P);
void delLastAnak(listanak &L, address_anak &P);
void delAfterAnak(listanak &L, address_anak &P, address_anak Prec);
void delPAnak(listanak &L, infotypeanak X);

void printInfo(listinduk L);
int nbList(listinduk L);
void printInfoAnak(listanak Lanak);
int nbListAnak(listanak Lanak);

void delAll(listinduk &L);

#endif
```

```C++
//multilist.cpp
#include "multilist.h"

boolean ListEmpty(listinduk L) {
    return L.first == Nil;
}

boolean ListEmptyAnak(listanak L) {
    return L.first == Nil;
}

void CreateList(listinduk &L) {
    L.first = Nil;
    L.last = Nil;
}

void CreateListAnak(listanak &L) {
    L.first = Nil;
    L.last = Nil;
}

address alokasi(infotypeinduk P) {
    address Q = new elemen_list_induk;
    Q->info = P;
    CreateListAnak(Q->lanak);
    Q->next = Nil;
    Q->prev = Nil;
    return Q;
}

address_anak alokasiAnak(infotypeanak P) {
    address_anak Q = new elemen_list_anak;
    Q->info = P;
    Q->next = Nil;
    Q->prev = Nil;
    return Q;
}

void dealokasi(address P) {
    delete P;
}

void dealokasiAnak(address_anak P) {
    delete P;
}

address findElm(listinduk L, infotypeinduk X) {
    address P = L.first;
    while (P != Nil && P->info != X) {
        P = P->next;
    }
    return P;
}

address_anak findElm(listanak Lanak, infotypeanak X) {
    address_anak P = Lanak.first;
    while (P != Nil && P->info != X) {
        P = P->next;
    }
    return P;
}

boolean fFindElm(listinduk L, address P) {
    address Q = L.first;
    while (Q != Nil && Q != P) {
        Q = Q->next;
    }
    return Q != Nil;
}

boolean fFindElmanak(listanak Lanak, address_anak P) {
    address_anak Q = Lanak.first;
    while (Q != Nil && Q != P) {
        Q = Q->next;
    }
    return Q != Nil;
}

address findBefore(listinduk L, address P) {
    if (P == Nil || P == L.first) return Nil;
    return P->prev;
}

address_anak findBeforeAnak(listanak Lanak, infotypeinduk X, address_anak P) {
    if (P == Nil || P == Lanak.first || P->info != X) return Nil;
    return P->prev;
}

void insertFirst(listinduk &L, address P) {
    if (ListEmpty(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->next = L.first;
        L.first->prev = P;
        L.first = P;
    }
}

void insertAfter(listinduk &L, address P, address Prec) {
    if (Prec == L.last) {
        insertLast(L, P);
    } else if (Prec != Nil) {
        P->next = Prec->next;
        P->prev = Prec;
        Prec->next->prev = P;
        Prec->next = P;
    }
}

void insertLast(listinduk &L, address P) {
    if (ListEmpty(L)) {
        insertFirst(L, P);
    } else {
        P->prev = L.last;
        L.last->next = P;
        L.last = P;
    }
}

void insertFirstAnak(listanak &L, address_anak P) {
    if (ListEmptyAnak(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->next = L.first;
        L.first->prev = P;
        L.first = P;
    }
}

void insertAfterAnak(listanak &L, address_anak P, address_anak Prec) {
    if (Prec == L.last) {
        insertLastAnak(L, P);
    } else if (Prec != Nil) {
        P->next = Prec->next;
        P->prev = Prec;
        Prec->next->prev = P;
        Prec->next = P;
    }
}

void insertLastAnak(listanak &L, address_anak P) {
    if (ListEmptyAnak(L)) {
        insertFirstAnak(L, P);
    } else {
        P->prev = L.last;
        L.last->next = P;
        L.last = P;
    }
}

void delFirst(listinduk &L, address &P) {
    if (ListEmpty(L)) {
        P = Nil;
        return;
    }
    P = L.first;
    if (L.first == L.last) {
        CreateList(L);
    } else {
        L.first = P->next;
        L.first->prev = Nil;
        P->next = Nil;
    }
}

void delLast(listinduk &L, address &P) {
    if (ListEmpty(L)) {
        P = Nil;
        return;
    }
    P = L.last;
    if (L.first == L.last) {
        CreateList(L);
    } else {
        L.last = P->prev;
        L.last->next = Nil;
        P->prev = Nil;
    }
}

void delAfter(listinduk &L, address &P, address Prec) {
    if (Prec == Nil || Prec->next == Nil) {
        P = Nil;
    } else if (Prec->next == L.last) {
        delLast(L, P);
    } else {
        P = Prec->next;
        Prec->next = P->next;
        P->next->prev = Prec;
        P->next = Nil;
        P->prev = Nil;
    }
}

void delp(listinduk &L, infotypeinduk X) {
    address P = findElm(L, X);
    if (P != Nil) {
        address_anak PA;
        while (!ListEmptyAnak(P->lanak)) {
            delFirstAnak(P->lanak, PA);
            dealokasiAnak(PA);
        }
        if (P == L.first) delFirst(L, P);
        else if (P == L.last) delLast(L, P);
        else delAfter(L, P, P->prev);
        dealokasi(P);
    }
}

void delFirstAnak(listanak &L, address_anak &P) {
    if (ListEmptyAnak(L)) {
        P = Nil;
        return;
    }
    P = L.first;
    if (L.first == L.last) {
        CreateListAnak(L);
    } else {
        L.first = P->next;
        L.first->prev = Nil;
        P->next = Nil;
    }
}

void delLastAnak(listanak &L, address_anak &P) {
    if (ListEmptyAnak(L)) {
        P = Nil;
        return;
    }
    P = L.last;
    if (L.first == L.last) {
        CreateListAnak(L);
    } else {
        L.last = P->prev;
        L.last->next = Nil;
        P->prev = Nil;
    }
}

void delAfterAnak(listanak &L, address_anak &P, address_anak Prec) {
    if (Prec == Nil || Prec->next == Nil) {
        P = Nil;
    } else if (Prec->next == L.last) {
        delLastAnak(L, P);
    } else {
        P = Prec->next;
        Prec->next = P->next;
        P->next->prev = Prec;
        P->next = Nil;
        P->prev = Nil;
    }
}

void delPAnak(listanak &L, infotypeanak X) {
    address_anak P = findElm(L, X);
    if (P != Nil) {
        if (P == L.first) delFirstAnak(L, P);
        else if (P == L.last) delLastAnak(L, P);
        else delAfterAnak(L, P, P->prev);
        dealokasiAnak(P);
    }
}

void printInfo(listinduk L) {
    address P = L.first;
    while (P != Nil) {
        cout << "Induk " << P->info << " -> Anak: ";
        printInfoAnak(P->lanak);
        cout << endl;
        P = P->next;
    }
}

int nbList(listinduk L) {
    int n = 0;
    for (address P = L.first; P != Nil; P = P->next) n++;
    return n;
}

void printInfoAnak(listanak Lanak) {
    address_anak P = Lanak.first;
    while (P != Nil) {
        cout << P->info << " ";
        P = P->next;
    }
}

int nbListAnak(listanak Lanak) {
    int n = 0;
    for (address_anak P = Lanak.first; P != Nil; P = P->next) n++;
    return n;
}

void delAll(listinduk &L) {
    while (!ListEmpty(L)) {
        delp(L, L.first->info);
    }
}
```

```C++
//main.cpp
#include "multilist.h"

int main() {
    listinduk L;
    CreateList(L);

    insertFirst(L, alokasi(1));
    insertLast(L, alokasi(3));
    insertAfter(L, alokasi(2), findElm(L, 1));

    address P = findElm(L, 1);
    insertFirstAnak(P->lanak, alokasiAnak(10));
    insertLastAnak(P->lanak, alokasiAnak(30));
    insertAfterAnak(P->lanak, alokasiAnak(20), findElm(P->lanak, 10));

    P = findElm(L, 3);
    insertLastAnak(P->lanak, alokasiAnak(40));

    printInfo(L);
    cout << "Jumlah induk: " << nbList(L) << endl;

    delPAnak(findElm(L, 1)->lanak, 20);
    delp(L, 3);

    cout << "\nSetelah hapus:" << endl;
    printInfo(L);

    delAll(L);
    return 0;
}
```
### Output Unguided 2 :

##### Output 1
![Screenshot Output Unguided 1_1](https://github.com/ignatiussteven/laprak-13/blob/main/Screenshot%202026-12-13%20234659.png)

Pada Latihan Nomor 2, program mengimplementasikan ADT Multi Linked List yang terdiri atas file multilist.h, multilist.cpp, dan main.cpp. File header multilist.h mendefinisikan struktur doubly linked list untuk listinduk dan listanak, di mana setiap node induk menyimpan sub-list lanak. Pada file multilist.cpp, fungsi alokasi dan penyisipan (insertFirst, insertAfter, insertLast) mengatur keterhubungan pointer next dan prev baik pada list induk maupun list anak. Untuk penghapusan induk melalui delp dan delAll, program terlebih dahulu mengosongkan seluruh isi lanak menggunakan perulangan sebelum mendealokasi node induknya. File main.cpp kemudian menguji seluruh fungsi tersebut mulai dari membuat list, menambah data induk beserta anaknya, menampilkan isi list, hingga menghapus data tertentu.

### 3. Buatlah ADT Multi Linked list sebagai berikut di dalam file “circularlist.h”

```C++
//circularlist.h
#ifndef CIRCULARLIST_H_INCLUDED
#define CIRCULARLIST_H_INCLUDED

#include <iostream>
#include <string>
using namespace std;

#define Nil NULL

struct mahasiswa {
    string nama;
    string nim;
    char jenis_kelamin;
    float ipk;
};

typedef mahasiswa infotype;
typedef struct ElmList *address;

struct ElmList {
    infotype info;
    address next;
};

struct List {
    address First;
};

void createList(List &L);
address alokasi(infotype x);
void dealokasi(address &P);
void insertFirst(List &L, address P);
void insertAfter(List &L, address Prec, address P);
void insertLast(List &L, address P);
void deleteFirst(List &L, address &P);
void deleteAfter(List &L, address Prec, address &P);
void deleteLast(List &L, address &P);
address findElm(List L, infotype x);
void printInfo(List L);

#endif
```

```C++
//circularlist.cpp
#include "circularlist.h"

void createList(List &L) {
    L.First = Nil;
}

address alokasi(infotype x) {
    address P = new ElmList;
    P->info = x;
    P->next = Nil;
    return P;
}

void dealokasi(address &P) {
    delete P;
    P = Nil;
}

void insertFirst(List &L, address P) {
    if (L.First == Nil) {
        L.First = P;
        P->next = P;
    } else {
        address Q = L.First;
        while (Q->next != L.First) Q = Q->next;
        P->next = L.First;
        Q->next = P;
        L.First = P;
    }
}

void insertAfter(List &L, address Prec, address P) {
    if (L.First == Nil) {
        insertFirst(L, P);
    } else if (Prec != Nil) {
        P->next = Prec->next;
        Prec->next = P;
    }
}

void insertLast(List &L, address P) {
    if (L.First == Nil) {
        insertFirst(L, P);
    } else {
        address Q = L.First;
        while (Q->next != L.First) Q = Q->next;
        Q->next = P;
        P->next = L.First;
    }
}

void deleteFirst(List &L, address &P) {
    if (L.First == Nil) {
        P = Nil;
        return;
    }
    P = L.First;
    if (P->next == L.First) {
        L.First = Nil;
    } else {
        address Q = L.First;
        while (Q->next != L.First) Q = Q->next;
        L.First = P->next;
        Q->next = L.First;
    }
    P->next = Nil;
}

void deleteAfter(List &L, address Prec, address &P) {
    if (L.First == Nil || Prec == Nil) {
        P = Nil;
        return;
    }
    P = Prec->next;
    if (P == L.First && P->next == L.First) {
        L.First = Nil;
    } else {
        if (P == L.First) L.First = P->next;
        Prec->next = P->next;
    }
    P->next = Nil;
}

void deleteLast(List &L, address &P) {
    if (L.First == Nil || L.First->next == L.First) {
        deleteFirst(L, P);
    } else {
        address Q = L.First;
        while (Q->next->next != L.First) Q = Q->next;
        P = Q->next;
        Q->next = L.First;
        P->next = Nil;
    }
}

address findElm(List L, infotype x) {
    if (L.First == Nil) return Nil;
    address P = L.First;
    do {
        if (P->info.nim == x.nim) return P;
        P = P->next;
    } while (P != L.First);
    return Nil;
}

void printInfo(List L) {
    if (L.First == Nil) return;
    address P = L.First;
    do {
        cout << "Nama : " << P->info.nama << endl;
        cout << "NIM  : " << P->info.nim << endl;
        cout << "L/P  : " << P->info.jenis_kelamin << endl;
        cout << "IPK  : " << P->info.ipk << endl << endl;
        P = P->next;
    } while (P != L.First);
}
```

```C++
//main.cpp
#include "circularlist.h"

address createData(string nama, string nim, char jenis_kelamin, float ipk) {
    infotype x;
    address P;
    x.nama = nama;
    x.nim = nim;
    x.jenis_kelamin = jenis_kelamin;
    x.ipk = ipk;
    P = alokasi(x);
    return P;
}

int main() {
    List L, A, B, L2;
    address P1 = Nil;
    address P2 = Nil;
    infotype x;
    createList(L);

    cout << "coba insert first, last, dan after" << endl;
    P1 = createData("Danu", "04", 'l', 4.0);
    insertFirst(L, P1);
    P1 = createData("Fahmi", "06", 'l', 3.45);
    insertLast(L, P1);
    P1 = createData("Bobi", "02", 'l', 3.71);
    insertFirst(L, P1);
    P1 = createData("Ali", "01", 'l', 3.3);
    insertFirst(L, P1);
    P1 = createData("Gita", "07", 'p', 3.75);
    insertLast(L, P1);

    x.nim = "07";
    P1 = findElm(L, x);
    P2 = createData("Hilmi", "08", 'p', 3.3);
    insertAfter(L, P1, P2);

    x.nim = "04";
    P1 = findElm(L, x);
    P2 = createData("Eli", "05", 'p', 3.4);
    insertAfter(L, P1, P2);

    x.nim = "02";
    P1 = findElm(L, x);
    P2 = createData("Cindi", "03", 'p', 3.5);
    insertAfter(L, P1, P2);

    printInfo(L);
    return 0;
}
```
### Output Unguided 3 :

##### Output 1
![Screenshot Output Unguided 3_1](https://github.com/ignatiussteven/laprak-13/blob/main/Screenshot%202026-12-13%20234901.png)

Pada Latihan Nomor 3, program mengimplementasikan ADT Circular Linked List untuk mengelola data mahasiswa yang meliputi nama, NIM, jenis kelamin, dan IPK. File circularlist.h mendeklarasikan tipe data mahasiswa serta 11 fungsi dan prosedur dasar list. Di dalam circularlist.cpp, setiap operasi penyisipan dan penghapusan selalu menjaga agar pointer next dari elemen terakhir tetap terhubung ke L.First. Fungsi findElm melakukan penelusuran melingkar menggunakan perulangan do-while untuk mencocokkan nim yang dicari dan berhenti saat kembali ke L.First. Selanjutnya, pada main.cpp, fungsi createData digunakan untuk membentuk node mahasiswa baru yang kemudian dimasukkan ke dalam list menggunakan insertFirst, insertLast, dan insertAfter hingga menghasilkan urutan data sesuai output pada modul.

## Kesimpulan
Multi Linked List sangat efektif digunakan untuk merepresentasikan data yang memiliki hubungan bertingkat atau satu-ke-banyak antara elemen induk dan elemen anak. Di sisi lain, Circular Linked List mempermudah penelusuran data secara melingkar karena elemen terakhir selalu terhubung kembali ke elemen awal. Keberhasilan implementasi kedua struktur data ini sangat bergantung pada ketepatan pengelolaan pointer dan dealokasi memori saat proses penyisipan maupun penghapusan elemen dilakukan.

## Referensi
Munir, Rinaldi. 2016. Algoritma dan Pemrograman dalam Bahasa Pascal, C, dan C++. Bandung: Informatika.

Cormen, Thomas H., Charles E. Leiserson, Ronald L. Rivest, dan Clifford Stein. 2009. Introduction to Algorithms (Edisi ke-3). Cambridge: MIT Press.

Weiss, Mark Allen. 2014. Data Structures and Algorithm Analysis in C++ (Edisi ke-4). Boston: Pearson.
