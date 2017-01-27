## Βρες την version που χρειάζεσαι

`gvm listall`

### και κατέβασέ την στο $HOME (ας πούμε με το curl) 

`curl -O https://storage.googleapis.com/golang/go1.7.4.linux-amd64.tar.gz`

### αποσυμπίεσε. Θα έχεις ένα directory ./go

`tar xvf go1.7.4.linux-amd64.tar.gz`

### Διόρθωσε τα δικαιώματα
`sudo  chown -R root:root ./go`

### Τοποθέτησε το στο τυπικό για εγκατάσταση της go path

`mv go /usr/local/go'

### Δήλωσε το PATH
 `vim ~/.profile`

export GOPATH=$HOME/gocode
export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin

`source ./profile`

και είμαι έτοιμος.







 

`