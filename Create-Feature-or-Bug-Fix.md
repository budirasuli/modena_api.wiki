Berikut langkah untuk menambah feature/bugfix pada repositori

1. Buat branch local dari branch _master_ . Buat nama branch dengan huruf kecil megikuti pola `feature/{jira issue number}-{description}`. Contoh : feature/chat-84-save-rental.
2. Berikutnya jika telah selesai melakukan perubahan/penambahan fitur, lakuan langkah : 
* git add . 
* git commit -m "[CHAT-84] API for save rental to website"
* git push origin feature/chat-84-save-rental
 