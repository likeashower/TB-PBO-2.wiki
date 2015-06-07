Prep Code - Tugas Besar PBO Java Semester 2


ANALISARUANGKELAS

 boolean analisis_string()  //menganalisis inputan berupa string jika a maka true
        if (a.equals("a")) 
            return true
            else 
            return false

boolean analisis_int() //menganalisis inputan berupa integer jika >=1 maka true 
        if ( i >= 1 ) 
            return true
            else 
            return false
        
    

        
ANALISARUANGKELAS1

abstract public interface AnalisaRuangKelas1 //interface yang nanti akan di implements ke kelas turunannya

 public abstract boolean analisis_string();



IDENTITAS RUANG KELAS

CLASS Cetakan_IdentitasKelas {

Private String Nama;
Private String Lokasi;
Private String Prodi_Fakultas;

SetVariable() //menentukan nilai
GetVariable() //mengembalikan nilai

}

CLASS IdentitasKelas {

Scanner agar user bisa menginputkan data;
Object - Deklarasi CLASS Cetakan_IdentitasKelas; //untuk menggunakan instance variable;
Deklarasi variable untuk digunakan dalam inputan;

INPUT Nama;
INPUT Lokasi;
INPUT Prodi_Fakultas;
//ketiganya menggunakan variable yang telah dideklarasi

SetNama(Variable)
SetLokasi(Variable)
SetProdi_Fakultas(Variable)
//menunjukkan bahwa variable yang telah dideklarasi sama dengan instance variable

}

KONDISI RUANG KELAS

CLASS Cetakan_KondisiKelas {

private int panjang;
private int lebar;
private int jumlah_kursi;
private int jumlah_pintu;
private int jumlah_jendela;


SetVariable()
GetVariable()

METHOD Hitung_Luas() {
panjang x lebar
}
METHOD Hitung_RasioLuas(){
luas / kursi
}
METHOD Analisis_PintuJendela() {
if jumlah pintu >= 2
then sesuai
if jumlah jendela >= 1
then sesuai
}
}

CLASS KondisiKelas {

Scanner untuk input;
Object - Deklarasi Class Cetakan_KondisiKelas();
Deklarasi variable untuk inputan;

INPUT panjang;
INPUT lebar;
INPUT jumlah_kursi;
INPUT jumlah_pintu;
INPUT jumlah_jendela;
//menggunakan variable yang sudah dideklarasi

SetPanjang(variable)
SetLebar(variable)
SetJumlah_Kursi(variable)
SetJumlah_Pintu(variable)
SetJumlah_Jendela(variable)
//menunjukkan bahwa variable yang telah dideklarasi sama dengan instance variable

}





JUMLAH, KONDISI, DAN POSISI SARANA

CLASS Cetakan_JmlKonPosisiSarana {

private int jml_steker;
private String kondisi_steker;
private String posisi_steker;

private int jml_kabelLCD;
private String kondisi_kabelLCD;
private String posisi_kabelLCD;

private int jml_lampu;
private String kondisi_lampu;
private String posisi_lampu;

private int jml_KipasAngin;
private String kondisi_KipasAngin;
private String posisi_KipasAngin;

private int jml_AC;
private String kondisi_AC;
private String posisi_AC;

private String SSID;
private String bandwidth;

private int jml_CCTV;
private String kondisi_CCTV;
private String posisi_CCTV;

SetVariable();
GetVariable();

METHOD Analisis_Kelistrikan() {

	If steker >=4
	then sesuai
	If steker baik >= 4
	then sesuai
	if posisi = dipojok ruang
	and posisi = dekat dosen
	then sesuai

	}
}

METHOD Analisis_LCD() {

	If LCD >= 1
	then sesuai
	if kabel LCD = berfungsi
	then sesuai
	If posisi = dekat dosen
	then sesuai

	}

METHOD Analisis_Lampu() {

	If jml Lampu >=18
	then sesuai
	If kondisi baik = 18
	then sesuai
	If possi = atap ruangan
	then sesuai

	}

METHOD Analisis_KipasAngin() {

	If jml Kipas >= 2
	Then sesuai
	If kondisi baik >= 2
	Then sesuai
	if posisi = atap ruangan
	Then sesuai
}


METHOD Analisis_AC() {
	
	If jml AC >=1
	Then sesuai
	If kondisi baik
	Then sesuai
	If posisi = dibelakang / samping 
	Then sesuai

}

METHOD Analisis_Internet() {
	
	If SSID = UMMHotspot
	Then sesuai
	If bisa login
	Then sesuai

}

METHOD Analisis_CCTV() {
	
	If CCTV = 2
	Then sesuai
	If kondisi baik = 2
	Then sesuai
	If posisi = depan 
and posisi = belakang
	Then sesuai

	}
}

CLASS JmlKonPosisiSarana {

Scanner untuk input;
Object - Deklarasi Class Cetakan_JmlKonPosisiSarana();
Deklarasi variable untuk inputan;

INPUT jml_steker
INPUT kondisi_steker
INPUT posisi_steker

INPUT jml_KabelLCD
INPUT kondisi_KabelLCD
INPUT posisi_KabelLCD

INPUT jml_lampu
INPUT kondisi_lampu
INPUT posisi_lampu

INPUT jml_KipasAngin
INPUT kondisi_KipasAngin
INPUT posisi_KipasAngin

INPUT jml_AC
INPUT kondisi_AC
INPUT posisi_AC

INPUT SSID
INPUT Bandwidth

INPUT jml_CCTV
INPUT kondisi_CCTV
INPUT posisi_CCTV
//menggunakan variable yang sudah dideklarasi

Setjml_lampu (variable)
Setkondisi_lampu(variable)
Setposisi_lampu (variable)

SetJml_KipasAnginvariable)
Setkondisi_KipasAngin (variable)
Setposisi_KipasAnginvariable)

Setjml_AC(variable)
Setkondisi_AC(variable)
Setposisi_AC(variable)

SetSSID(variable)
SetBandwidth(variable)

Setjml_CCTV(variable)
Setkondisi_CCTV(variable)
Setposisi_CCTV(variable)
//menunjukkan bahwa variable yang telah dideklarasi sama dengan instance variable


}





LINGKUNGAN RUANG KELAS

CLASS Cetakan_LingRuangKelas {

private String kondisi_lantai;
private String kondisi_dinding;
private String kondisi_atap;
private String kondisi_pintu;
private String kondisi_jendela;

SetVariable();
GetVariable();

METHOD Analisis_Kebersihan() {
	If bersih
	Then sesuai
}

}

CLASS LingRuangKelas {

Scanner untuk input;
Object - Deklarasi Class Cetakan_KondisiKelas();
Deklarasi variable untuk inputan;

INPUT kondisi_lantai
INPUT kondisi_dinding
INPUT kondisi_atap
INPUT kondisi_pintu
INPUT kondisi_jendela
//menggunakan variable yang sudah dideklarasi

Setkondisi_lantai(variable)
Setkondisi_dinding(variable)
Setkondisi_atap (variable)
Setkondisi_pintu(variable)
Setkondisi_jendela(variable)
//menunjukkan bahwa variable yang telah dideklarasi sama dengan instance variable

Deklarasi METHOD Analisis_Kebersihan();
// untuk menentukan output / hasil

}







KEBERSIHAN RUANG KELAS

CLASS Cetakan_KebersihanRK {

private String sirkulasi_udara;
private int Nilai_Pencahayaan;
private int kelembapan;
private int suhu;

SetVariable();
GetVariable();

METHOD Analisis_SirkulasiUdara() {

	If lancar
	Then sesuai
	}

METHOD Analisis_Pencahayaan() {

	If 250 >= cahaya <= 350
Then sesuai
}

METHOD Analisis_ Kelembapan() {

	If 70 >= lembap <= 80	
Then sesuai
}

METHOD Analisis_ Suhu(){

	If 25 >= suhu <= 35
Then sesuai
}

}

CLASS KebersihanRK {

Scanner untuk input;
Object - Deklarasi Class Cetakan_KondisiKelas();
Deklarasi variable untuk inputan;

INPUT sirkulasi_udara;
INPUT nilai_pencahayaan;
INPUT kelembapan;
INPUT suhu;
//menggunakan variable yang sudah dideklarasi

Setsirkulasi_udara(variable)
SetNilai_pencahayaan(variable)
Setkelembapan(variable)
SetSuhu(variable)
//menunjukkan bahwa variable yang telah dideklarasi sama dengan instance variable

Deklarasi METHOD Analisis_SirkulasiUdara();
Deklarasi METHOD Analisis_Pencahayaan ();
Deklarasi METHOD Analisis_ Kelembapan();
Deklarasi METHOD Analisis_ Suhu();
// untuk menentukan output / hasil

}

KENYAMANAN RUANG KELAS 

CLASS Cetakan_KenyamananRK {

private string kebisingan;
private string bau;
private string kebocoran;
private string kerusakan;
private string keausan;

SetVariable();
GetVariable();



METHOD Analisis_kebisingan() {
	If tidak bising
Then sesuai
}

METHOD Analisis_bau() {
	If tidak bau
Then sesuai
}


METHOD Analisis_Kebocoran() {
	If tidak bocor
Then sesuai
}

METHOD Analisis_ Kerusakan(){
	If tidak aus
Then sesuai
}

METHOD Analisis_Keausan() {
	If tidak aus
Then sesuai
}

}

CLASS KenyamananRK {

Scanner untuk input;
Object - Deklarasi Class Cetakan_KondisiKelas();
Deklarasi variable untuk inputan;

INPUT kebisingan;
INPUT bau;
INPUT kebocoran;
INPUT kerusakkan;
INPUT keausan;
//menggunakan variable yang sudah dideklarasi

Setkebisingan(variable)
Setkebauan(variable)
Setkebocoran(variable)
Setkerusakkan(variable)
//menunjukkan bahwa variable yang telah dideklarasi sama dengan instance variable

Deklarasi METHOD Analisis_kebisingan();
Deklarasi METHOD Analisis_bau();
Deklarasi METHOD Analisis_ kebocoran();
Deklarasi METHOD Analisis_ kerusakkan();
Deklarasi METHOD Analisis_ keausan();
// untuk menentukan output / hasil

}
KEAMANAN RUANG KELAS

CLASS Cetakan_KeamananRK {

private string kekokohan;
private string kunci_PintuJendela;
private string kemanan;

SetVariable();
GetVariable();

METHOD Analisis_Kekokohan() {
	If kokoh
Then sesuai
}

METHOD Analisis_ kunciPintuJendela(){
	If ada
Then sesuai
}

METHOD Analisis_kemanan() {
	If aman
Then sesuai
}

}

CLASS KeamananRK {

Scanner untuk input;
Object - Deklarasi Class Cetakan_KondisiKelas();
Deklarasi variable untuk inputan;

INPUT kekokohan;
INPUT kunci_pintujendela;
INPUT kemanan;
//menggunakan variable yang sudah dideklarasi

SetKekokohan (variable)
SetKunci(variable)
SetKeamanan(variable)
//menunjukkan bahwa variable yang telah dideklarasi sama dengan instance variable

Deklarasi METHOD Analisis_kekokohan();
Deklarasi METHOD Analisis_kunciPintuJendela();
Deklarasi METHOD Analisis_ Keamanan();
// untuk menentukan output / hasil


MAIN CLASS

Class TestKelas {

METHOD void main (String[] args) {
Object - Declare CLASS IdentitasKelas 
Object - Declare CLASS KondisiKelas 
Object - Declare CLASS JmlKonPosisiSarana
Object - Declare CLASS LingRuangKelas 
Object - Declare CLASS KebersihanRK 
Object - Declare CLASS KenyamananRK 
Object - Declare CLASS Cetakan_KeamananRK

OUTPUT Hasil list inputan;

DECISION Edit inputan?
	If Ya maka Edit
	If tidak maka Selesai
	}
}
