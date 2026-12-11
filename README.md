# Bot-Polusi
import random
import discord
from discord.ext import commands

# Mengaktifkan intents agar bot bisa membaca isi pesan (command)
intents = discord.Intents.default()
intents.message_content = True

# Membuat objek bot dengan prefix tanda seru (!)
bot = commands.Bot(command_prefix="!", intents=intents)

# Database sederhana berisi kategori sampah dan cara mengolahnya
data_sampah = {
    "botol kaca": {
        "kategori": "Anorganik (Bisa Didaur Ulang)",
        "cara_olah": (
            "Bilas sampai bersih, lepas tutupnya, lalu kumpulkan terpisah biar"
            " nggak pecah. Bisa disetor ke bank sampah atau dijadiin pot/vas"
            " estetik!"
        ),
    },
    "botol plastik": {
        "kategori": "Anorganik (Bisa Didaur Ulang)",
        "cara_olah": (
            "Kosongkan isinya, bilas dikit, terus gepengin biar hemat tempat."
            " Kumpulin di wadah khusus buat disetor ke bank sampah."
        ),
    },
    "sisa makanan": {
        "kategori": "Organik (Mudah Terurai)",
        "cara_olah": (
            "Pisahin dari plastik! Kamu bisa mulai bikin kompos simpel pakai"
            " ember bekas atau biopori di rumah."
        ),
    },
    "kardus": {
        "kategori": "Anorganik (Kertas)",
        "cara_olah": (
            "Pastikan kardusnya kering dan nggak kena minyak. Lipat biar"
            " gepeng, lalu simpan buat didaur ulang."
        ),
    },
    "baterai": {
        "kategori": "B3 (Bahan Berbahaya & Beracun)",
        "cara_olah": (
            "JANGAN dibuang ke tempat sampah biasa! Simpan di botol kering"
            " terpisah dan serahkan ke dropbox sampah elektronik terdekat."
        ),
    },
}


# Event saat bot berhasil online
@bot.event
async def on_ready():
    print(f"Mantap! {bot.user} udah online dan siap bantu pilah sampah!")


# Command utama: !cek <nama_barang>
@bot.command()
async def cek(ctx, *, nama_barang: str = None):
    # Jika user cuma ketik !cek tanpa nama barang
    if nama_barang is None:
        await ctx.send(
            "Eh, barangnya belum disebutin! Coba ketik kayak gini ya: `!cek"
            " botol kaca`"
        )
        return

    # Ubah input jadi huruf kecil semua biar pencarian akurat
    barang_dicari = nama_barang.lower().strip()

    if barang_dicari in data_sampah:
        info = data_sampah[barang_dicari]
        pesan = (
            f"🔍 **Hasil Cek: {barang_dicari.title()}**\n"
            f"🗂️ **Kategori:** {info['kategori']}\n"
            f"♻️ **Cara Olah:** {info['cara_olah']}"
        )
        await ctx.send(pesan)
    else:
        await ctx.send(
            f"Waduh, **{nama_barang}** belum ada di daftar aku nih 😅.\n"
            "Coba cek barang lain kayak: `botol kaca`, `botol plastik`, `sisa"
            " makanan`, `kardus`, atau `baterai`."
        )


# Command tambahan (opsional) buat kasih tips singkat ke pemula
@bot.command()
async def tips(ctx):
    daftar_tips = [
        (
            "Mulai dari yang gampang: siapin 2 tempat sampah di kamar/rumah"
            " (1 buat organik, 1 buat anorganik)."
        ),
        (
            "Biasain bilas wadah bekas makanan/minuman sebelum dibuang biar"
            " nggak bau dan gampang didaur ulang."
        ),
        "Bawa botol minum sendiri pas keluar rumah biar sampah plastik berkurang!",
    ]
    await ctx.send(f"💡 **Tips Hari Ini:** {random.choice(daftar_tips)}")


# Jalankan bot (ganti dengan token bot Discord milikmu)
bot.run("sengaja saya sembunyikan disini")
