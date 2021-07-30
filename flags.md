  -c int
        The number of concurrent requests which may be outstanding at any one time (default 1)

  -d int
        the database you would like to use (0 = pmdb 1 = etcd)

  -ep string
        endpoints seperated by comas ex.http://127.0.0.100:2380,http://127.0.0.101:2380 (default "http://127.0.0.100:2380,http://127.0.0.101:2380,http://127.0.0.102:2380,http://127.0.0.103:2380,http://127.0.0.104:2380")

  -kp string
        specify a key prefix (default "key")

  -ks int
        size of the key in bytes. min:1 byte. ‘0’ means that the size is random

  -n int
        number of operations (default 1)

  -pp float
        percentage of puts versus gets. 0.50 means 50% put 50% get (default 0.5)

  -s int
        seed to the random number generator (default 1627669184637325227)

  -vs int
        size of the value in bytes. min:16 bytes. ‘0’ means that the size is random