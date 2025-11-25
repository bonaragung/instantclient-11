# Install PDO_OCI on Plesk (PHP 8.3 - Oracle Instant Client 11g)

Panduan ini digunakan untuk melakukan instalasi ekstensi **PDO_OCI** pada server Linux yang menggunakan **Plesk** (PHP 8.3) dengan **Oracle Instant Client 11.2**.

---

## 📌 1. Download Oracle Instant Client

Download kedua file berikut dari Oracle:

- `instantclient-basic-linux.x64-11.2.0.4.0.zip`
- `instantclient-sdk-linux.x64-11.2.0.4.0.zip`

Upload ke server (misalnya ke `/tmp`).

---

## 📂 2. Extract Instant Client

```bash
cd /opt
unzip /tmp/instantclient-basic-linux.x64-11.2.0.4.0.zip
unzip /tmp/instantclient-sdk-linux.x64-11.2.0.4.0.zip
```

## 3. Buat Symbolic Links Library
```bash
cd /opt/instantclient_11_2 
ln -sf libclntsh.so.11.1 libclntsh.so 
ln -sf libocci.so.11.1 libocci.so
```

## 4. Buat symbolic link untuk include 
```bash
ln -s /opt/instantclient_11_2/sdk/include /opt/instantclient_11_2/include
```
# Setup Environment Variables

## 5. Buat file konfigurasi Oracle 
```bash
nano /etc/profile.d/oracle.sh

export ORACLE_HOME=/opt/instantclient_11_2 
export LD_LIBRARY_PATH=$ORACLE_HOME:$LD_LIBRARY_PATH 
export PATH=$ORACLE_HOME:$PATH

# Load environment 

source /etc/profile.d/oracle.sh

```

## 6. Tambahkan ke ld.so.conf ( Di Dalam Direktori instantclient_11_2 )
```bash
echo "/opt/instantclient_11_2" > /etc/ld.so.conf.d/oracle.conf
ldconfig
```
# Install Dependencies

## 7. Install tools compile dan PHP development 

```bash
apt-get install gcc make autoconf libaio1 plesk-php83-dev git
```

# Clone source dari GitHub
```bash
cd /tmp
Git clone https://github.com/bonaragung/pecl-database-pdo_oci.git
cd pecl-database-pdo_oci
```

# Compile ( Masih Di Dalam Direktori pecl-database-pdo_oci )
```bash
/opt/plesk/php/8.3/bin/phpize
./configure --with-pdo-oci=instantclient,/opt/instantclient_11_2 --with-php-config=/opt/plesk/php/8.3/bin/php-config 
make
make install
```
## Kalau gagal Harus di clean dulu
```bash
/opt/plesk/php/8.3/bin/phpize --clean
```

## Via Plesk Panel GUI (Paling Mudah)

Tools & Settings → PHP Settings
"Additional configuration directives"
Tambahkan

```bash
extension=pdo_oci.so
```
