# Pengkondisian pada Golang

## IF statement

### IF ELSE

```
var angka int = 12

if angka > 10 {
    fmt.Println("Angka", angka, "Lebih besar dari 10")
} else {
    fmt.Println("Angka lebih kecil dari 10")
}
```

### ELSE IF

```
var angka int = 22

if angka > 10 {
    fmt.Println("Angka", angka, "Lebih besar dari 10")
} angka > 20 {
    fmt.Printlin("Angka", angka, "Lebih besar dari 20")
} else {
    fmt.Println("Angka lebih kecil dari 10")
}
```

### IF dengan Short Statement

Membuat sebuah variabel inisiasi yang digunakan sebagai perbandingan pada IF. Variabel tersebut bersifat lokal pada IF tersebut.


Format sintaksnya: ***if short-statement; perbandingan {}***


```
var Kota string = "Jakarta"

if length := len(Kota); length > 5 {
    fmt.Println("Panjang Variable lebih dari 5)
}
```

## Switch