/*
 * Proje Konusu: Bolum Tanitim Gunleri Analizi (Soru 19.44)
 * Aciklama: tanitim.txt dosyasindaki aday ogrenci kayitlarini okuyarak
 *           en fazla tanitimi yapilan muhendislik bolumunu bulur ve
 *           sonucu bilgi.txt dosyasina kaydeder.
 */

#include <stdio.h>
#include <string.h>

#define BOLUM_SAYISI 5
#define SATIR_BOYUTU 256

/* Bolum bilgilerini bir arada tutmak icin Struct yapisi (Struct Kriteri) */
struct Bolum {
    char kod[10];   /* Bolum kisaltmasi (BIL, END, MAK, EEM, BME) */
    int kisiSayisi; /* Bolum hakkinda bilgi alan aday ogrenci sayisi */
};

/* Fonksiyon Prototipleri (Pointer Kriteri icin pointer parametreler kullanildi) */
void bolumSayacArtir(struct Bolum *bolumDizisi, int boyut, const char *okunanKod);
struct Bolum* enFazlaTanitilanBul(struct Bolum *bolumDizisi, int boyut);

int main(void) {
    /* 5 muhendislik bolumunun baslangic degerleriyle Struct dizisi olarak tanimlanmasi */
    struct Bolum bolumler[BOLUM_SAYISI] = {
        {"BIL", 0},
        {"END", 0},
        {"MAK", 0},
        {"EEM", 0},
        {"BME", 0}
    };

    /* Giris dosyasini okuma ("r") modunda acma */
    FILE *girisDosyasi = fopen("tanitim.txt", "r");
    if (girisDosyasi == NULL) {
        printf("HATA: tanitim.txt dosyasi bulunamadi veya acilamadi!\n");
        return 1;
    }

    char satir[SATIR_BOYUTU];

    /* Dosyayi satir satir sonuna kadar oku */
    while (fgets(satir, sizeof(satir), girisDosyasi) != NULL) {
        /* Satirdaki kelimeleri bosluk ve satir sonu karakterlerine gore parcala */
        char *kelime = strtok(satir, " \t\r\n");
        int kelimeSirasi = 0;

        while (kelime != NULL) {
            kelimeSirasi++;
            /*
             * Her satirdaki 1. kelime Ad, 2. kelime Soyad oldugu icin
             * sadece 3. ve sonraki kelimeleri (bolum kodlarini) kontrol et.
             */
            if (kelimeSirasi > 2) {
                bolumSayacArtir(bolumler, BOLUM_SAYISI, kelime);
            }
            /* Satirdaki bir sonraki kelimeye gec */
            kelime = strtok(NULL, " \t\r\n");
        }
    }

    /* Okuma islemi bittiginde giris dosyasini kapat */
    fclose(girisDosyasi);

    /* Pointer donduren fonksiyon ile en cok bilgi alinan bolumun adresini bul */
    struct Bolum *enCokTanitilan = enFazlaTanitilanBul(bolumler, BOLUM_SAYISI);

    /* Cikis dosyasini yazma ("w") modunda olustur */
    FILE *cikisDosyasi = fopen("bilgi.txt", "w");
    if (cikisDosyasi == NULL) {
        printf("HATA: bilgi.txt dosyasi olusturulamadi!\n");
        return 1;
    }

    /* Sonuclari soruda istenen formatta bilgi.txt dosyasina yazdir */
    fprintf(cikisDosyasi, "En fazla bilgi alinan bolum: %s\n", enCokTanitilan->kod);
    fprintf(cikisDosyasi, "%d kisiye tanitilmistir\n", enCokTanitilan->kisiSayisi);

    /* Cikis dosyasini kapat */
    fclose(cikisDosyasi);

    /* Rapor ekran ciktisi icin konsola bilgilendirme yazdir */
    printf("Islem basariyla tamamlandi. Sonuclar bilgi.txt dosyasina kaydedildi.\n");
    printf("--------------------------------------------------\n");
    printf("En fazla bilgi alinan bolum: %s\n", enCokTanitilan->kod);
    printf("%d kisiye tanitilmistir\n", enCokTanitilan->kisiSayisi);

    return 0;
}

/*
 * Fonksiyon: bolumSayacArtir
 * Amac: Okunan bolum kodunu struct dizisi icinde pointer aritmetigi ile arar,
 *       eslesme buldugunda ilgili bolumun sayacini 1 artirir.
 */
void bolumSayacArtir(struct Bolum *bolumDizisi, int boyut, const char *okunanKod) {
    for (int i = 0; i < boyut; i++) {
        /* Pointer aritmetigi (bolumDizisi + i) ve ok (->) operatoru kullanimi */
        if (strcmp((bolumDizisi + i)->kod, okunanKod) == 0) {
            (bolumDizisi + i)->kisiSayisi++;
            break;
        }
    }
}

/*
 * Fonksiyon: enFazlaTanitilanBul
 * Amac: Struct dizisini pointer ile tarayarak kisiSayisi en yuksek olan
 *       bolumun bellek adresini (pointer) dondurur.
 */
struct Bolum* enFazlaTanitilanBul(struct Bolum *bolumDizisi, int boyut) {
    struct Bolum *enFazlaPtr = bolumDizisi; /* Ilk elemani en fazla kabul et */

    for (int i = 1; i < boyut; i++) {
        if ((bolumDizisi + i)->kisiSayisi > enFazlaPtr->kisiSayisi) {
            enFazlaPtr = (bolumDizisi + i); /* Yeni en buyuk elemanin adresini tut */
        }
    }
    return enFazlaPtr;
}
