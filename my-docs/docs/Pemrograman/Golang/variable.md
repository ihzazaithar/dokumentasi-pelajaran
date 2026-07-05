# Variable pada Golang

## Apa itu Variable?

Variable adalah tempat untuk menyimpan data.

Setiap variable di Golang harus digunakan setelah dideklarasi. Jika tidak, maka program akan error dengan pesan **declared and not used: namaVariable**.

Deklarasi variable di Golang bisa tanpa menentukan tipe-datanya. Tetapi, harus langsung diisi value dari variable tersebut.
```
var namaVar = "Ini adalah String"
```
Tipe datanya akan sesuai dengan value saat pertama kali dideklarasikan sepanjang program. Jadi ketika ditengah jalan ingin mengganti value dengan tipe data lain, maka akan error

Atau dipersingkat dengan menghapus var dan mengubah tanda sama dengan (=) dengan titik sama dengan (:=). Lakukan saat pendeklarasi pertama kali saja.
```
namaVar := "Ini adalah String"
```

Ketika hanya ingin mendeklarasi variable tanpa data
```
var namaVar string
```

Deklarasi Multi Variable
```
var (
    namaVariable1, namaVariable2 string
    namaVariable3 int
    namaVariable = true
)
```

## Variable const

Const adalah variable yang valuenya tidak bisa diubah setelah pertama kali dideklarasikan. Saat pendeklarasian cosnt wajib langsung dikasih data.

Perbedaan dengan variable biasa, const jika tidak langsung digunakan maka tidak menghasilkan error.

Pendeklarasian const tidak menggunakan keyword **

