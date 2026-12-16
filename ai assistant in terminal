AI BERJALAN DITERMINAL DENGAN SCRIPT PYTHON DAN PEMANGGILAN API(GEMINI): 
from google import genai
from google.genai import errors

# 1. Masukkan 1 API Key Google AI Studio Anda
client = genai.Client(api_key= "MASUKAN API DISINI --> DIDAPAT DARI AI STUDIO")

# 2. Daftar model gratis Google (otomatis pindah jika kena limit)
daftar_model = [
    "gemini-3.5-flash-lite",
    "gemini-4-hydrogen",
    "gemma-4-31b-it"
]

# Menyimpan riwayat obrolan agar AI tetap ingat percakapan sebelumnya
riwayat_chat = []

print("=== Asisten AI Google Siap! (Ketik 'keluar' untuk berhenti) ===\n")

while True:
    pertanyaan = input("Anda: ")
    
    if pertanyaan.lower() == "keluar":
        print("Sesi selesai!")
        break
    
    # Tambahkan pertanyaan Anda ke riwayat
    riwayat_chat.append({"role": "user", "parts": [{"text": pertanyaan}]})
    
    berhasil = False
    for nama_model in daftar_model:
        try:
            response = client.models.generate_content(
                model=nama_model,
                contents=riwayat_chat
            )
            jawaban = response.text
            print(f"\nAI ({nama_model}): {jawaban}\n")
            
            # Simpan jawaban AI ke riwayat agar nyambung ke pertanyaan berikutnya
            riwayat_chat.append({"role": "model", "parts": [{"text": jawaban}]})
            berhasil = True
            break
            
        except errors.APIError as e:
            if e.code in (429, 503):
                print(f"[{nama_model} sibuk/limit, pindah ke cadangan...]")
                continue
            else:
                print(f"Terjadi error: {e}")
                berhasil = True
                break
                
    if not berhasil:
        print("\nSemua model sedang penuh sementara, tunggu 1 menit lalu tanya lagi.\n")
        riwayat_chat.pop() # Hapus pertanyaan terakhir yang gagal diproses
