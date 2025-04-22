#how installation wireguard (server&client)
1. pastikan sudah install wireguard di pc server/client dengan command 

apt install wireguard

2. dapatkan privat dan public key (sudah tersedia dan diberikan oleh panitia)

wg genkey | tee privatekey | wg pubkey > publickkey lalu enter. 
untuk melihat file key ketik ls. 
setelah itu baca privat key menggunakan cat privatekey

3. copy key dan masuk ke directory vim /etc/wireguard/wg0.conf
pastikan kalian sudah masuk ke dalam super user/root untuk mengaksesnya!

4. masukkan template untuk server ke dalam directory
ketik wg-quick up wg0 untuk menjalankan vpn pada server



#untuk client
1. sama tata caranya seperti yang server.
setelah itu,ketikkan command wg dan copy.





kembali ke pc server dan mengetikkan command  sudo wg set wg0 peer <masukkan kunci> allowed-ips
