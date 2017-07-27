## CASMinMin\\`CASMinMin`

Kelas utama dari project ini. Kelas ini yang akan menangani login ke `(sso|cas).unpar.ac.id`. Kelas ini akan membutuhkan [Service](Service.md) dan [Identity](Identity.md) untuk login atau anda dapat berikan [Cookie](#cookie) jika anda pernah login dan menyimpan informasi cookienya.

### Daftar Isi

#### Method

- [__construct(Services\ServiceBase \$service=`null`, Identity\IdentityBase \$identity=`null`)](#__construct)
- [login_identity(Identity\Identity \$identity=`null`)](#login_identity)
- [login_service(Services\Service \$service=`null`)](#login_service)
- [login(Services\Service $service=`null`)](#login_service)
- [set_cookie_file(\$filePath, \$reuseCookie=false)](#set_cookie_file)
- [reset_cookie(\$hardReset=`true`)](#reset_cookie)

### Method Umum

####  __construct

```php
public function __construct(Services\ServiceBase $service=null, Identity\IdentityBase $identity=null)
```

Akan dipanggil saat anda membuat kelas ini. Method ini hanya akan menyimpan informasi service dan identitas pelogin ke memory.

- `$service` *Services\ServiceBase*, Service target yang akan di loginkan.
- `$identity` *Identity\IdentityBase*, Identitas untuk login dari user.

#### login_identity

```php
public function login_identity(Identity\IdentityBase $identity=null)
```

Mengubah informasi login menjadi identitas lain (maksudnya meng*override* identitas login).

- `$identity` *Identity\IdentityBase*, Identitas untuk login dari user.

#### login_service

```php
public function login_service(Services\ServiceBase $service=null)
```

Alias dari 

```php
public function login(Services\Service $service=null)
```

Meloginkan service yang diberikan.

- `$service` *Services\ServiceBase*, Service target yang akan di loginkan.

### Cookie

Method seputar Cookie.

#### set_cookie_file

```php
public function set_cookie_file($filePath, $reuseCookie=false)
```

Digunakan untuk taro kuki ke file. Cookie akan ditaruh dalam bentuk JSON, informasi ini berdasar pada `FileCookieJar` punya `GuzzleHttp`.

- `$filePath` *string*, Lokasi menuju tempat file kuki disimpan.
- `$reuseCookie` *bool*, Me*merge* kuki ke file kuki yang ditetapkan.


#### reset_cookie

```php
public function reset_cookie($hardReset=true)
```

Reset kuki menjadi statis, disimpan pada memory. Jika `$hardReset` dibuat *true*, maka akan membuat list baru untuk kuki, dan disimpan di memori.

- `$dhardReset` *bool*,  Buat list kuki baru, dan buang yang lama. Kuki akan disimpan di memori.