# CASMinMin

**CASMinMin** adalah interface untuk program anda mengakses fitur UNPAR yang butuh login ke CAS, contohnya Student Portal. Project ini dibuat hanya untuk kesenangan. Jika pihak penyedia merasa keberatan, mohon hubungi email saya (jurusan 73, npm 11, angkatan 16, mohon *compose* sendiri 😩😩).



## Minimum Requirement

Project ini menggunakan Composer untuk manajemen dependency, silahkan lihat masing masing dependency yang ada di sana.

Project ini dibuat dengan PHP7.0, namun support PHP 5.6 (untested), dan PHP7.1(untested).

## Daftar isi dokumentasi

- CASMinMin\\[CASMinMin](CASMinMin.md)() -- Kelas utama dari project ini.
- CASMinMin\Identity\\[Generic](Identity_Generic.md)() -- Kelas Identitas, versi general.
- CASMinMin\Identity\\[NPM](Identity_NPM.md)() -- Kelas Identitas, versi menggunakan NPM.
- CASMinMin\Services\\[StudentPortal](Service_StudentPortal)() -- Kelas yang akan mencoba mengontak Student Portal UNPAR.

### Base Class

Kelas ini adalah kelas dasar / Interface yang digunakan untuk meseragamkan semua API yang diperlukan. Jadi jika anda membuat sendiri aplikasi anda, anda hanya perlu meng*implement* kelas ini dan melengkapi method method yang diperlukan.

- CASMinMin\Identity\\[IdentityBase](Identity_IdentityBase.md)
- CASMinMin\Services\\[ServicesBase](Services_ServicesBase.md)