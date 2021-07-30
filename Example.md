Once lkvt is built using `go build`

you can call it with `./lkvt` and specify what you want lkvt to do using the flags

Here is how you would have lkvt execute 100 puts with a key with prefix "test" and size of 15 bytes with a value of 150 bytes with seed ID 99 in the database pmdb with 5 concurrent operations performing the puts:

./lkvt -d 0 -ks 15 -kp test -s 99 -vs 150 -n 100 -pp 1 -c 5

here is the same operation but with a split of 50 puts and 50 gets:

./lkvt -d 0 -ks 15 -kp test -s 99 -vs 150 -n 100 -pp .5 -c 5