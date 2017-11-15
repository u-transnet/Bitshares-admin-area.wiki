#### IP: 
http://188.166.90.74:8000
#### Usage sample:
##### Request
<pre>
$ curl -H "Content-Type: application/json" -X POST -d '{"is_testnet":true, "owner_wif": "5JGu6HGDReuT8esoSznB43StL7ZqJKnEkn5vhDrz1QC8CUUcRFA"}' http://188.166.90.74:8000/get_current_block_num
</pre>
##### Response
<pre>
{"current_block_num": 12312850}
</pre>

