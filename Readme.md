
print("AKILLI GÜVENLİK KAPISI")

rol = input("Rolünüzü giriniz: ")
guvenlik = int(input("Güvenlik derecenizi giriniz: "))

rol = rol.lower()

if rol == "yonetici":
    print("Erişim izni verildi. Hoş Geldiniz Sayın Yönetici.")

elif rol == "personel":
    if guvenlik >= 3:
        print("Erişim izni verildi. Laboratuvar alanına geçebilirsiniz.")
    else:
        print("Erişim engellendi. Yetersiz güvenlik derecesi!")

else:
    print("Hatalı rol tanımlaması! Güvenlik protokolü devreye girdi.")
