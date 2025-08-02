# Simpan dokumen HTML sebagai file yang bisa diunduh atau diunggah ke platform lain
html_content = """
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Daftar Harga Perpanjangan Membership - Fit Hub Kalimalang</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: #f5f7fa;
      margin: 0;
      padding: 0;
      color: #333;
    }
    header {
      background: #0e4d92;
      color: white;
      padding: 2rem;
      text-align: center;
    }
    h1 {
      margin: 0;
      font-size: 2rem;
    }
    .container {
      max-width: 700px;
      margin: auto;
      padding: 2rem;
    }
    .card {
      background: white;
      border-radius: 12px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      padding: 1.5rem;
      margin-bottom: 1.5rem;
    }
    .price {
      font-size: 1.2rem;
      margin: 0.5rem 0;
    }
    .discounted {
      color: #0e4d92;
      font-weight: bold;
    }
    .gift {
      background: #e0f7fa;
      padding: 0.5rem;
      border-radius: 8px;
      margin-top: 0.5rem;
      color: #00796b;
    }
    .payment-methods {
      background: #fff3e0;
      padding: 1rem;
      border-radius: 10px;
    }
    .cta {
      text-align: center;
      margin-top: 2rem;
    }
    .cta a {
      background: #0e4d92;
      color: white;
      padding: 1rem 2rem;
      border-radius: 10px;
      text-decoration: none;
      font-size: 1.1rem;
      transition: 0.3s;
    }
    .cta a:hover {
      background: #093870;
    }
    .note {
      text-align: center;
      margin-top: 1rem;
      color: #d84315;
    }
  </style>
</head>
<body>
  <header>
    <h1>Daftar Harga Perpanjangan Membership</h1>
    <p>Fit Hub Kalimalang</p>
  </header>
  <div class="container">

    <div class="card">
      <h2>📌 3 Bulan</h2>
      <p class="price">Rp 1.155.000 → <span class="discounted">Rp 1.097.250</span></p>
    </div>

    <div class="card">
      <h2>📌 6 Bulan</h2>
      <p class="price"><s>Rp 1.950.000</s> → <span class="discounted">Rp 1.755.000</span></p>
    </div>

    <div class="card">
      <h2>📌 12 Bulan</h2>
      <p class="price"><s>Rp 3.300.000</s> → <span class="discounted">Rp 2.970.000</span></p>
      <div class="gift">🎁 Bonus: Shoes Bag</div>
    </div>

    <div class="card">
      <h2>📌 18 Bulan</h2>
      <p class="price"><s>Rp 4.662.000</s> → <span class="discounted">Rp 3.962.700</span></p>
      <div class="gift">🎁 Bonus: Shower Bag + Shoes Bag</div>
    </div>

    <div class="card">
      <h2>📌 24 Bulan</h2>
      <p class="price"><s>Rp 5.976.000</s> → <span class="discounted">Rp 4.780.800</span></p>
      <div class="gift">🎁 Bonus: Travel Bag + Tumbler</div>
    </div>

    <div class="card payment-methods">
      <h3>Metode Pembayaran:</h3>
      <ul>
        <li>Transfer Virtual Account (BCA)</li>
        <li>QRIS</li>
        <li>Debit All Bank</li>
        <li>Kartu Kredit (Minimal Ketentuan Berlaku)</li>
        <li>E-Commerce (Shopee, Kredivo, Indodana, dll)</li>
      </ul>
    </div>

    <div class="note">
      🕐 Berlaku hanya sampai <strong>02 - 05 Agustus 2025</strong>!
    </div>

    <div class="cta">
      <a href="https://wa.me/6285117175671" target="_blank">Hubungi CS Sekarang via WhatsApp</a>
    </div>

  </div>
</body>
</html>
"""

# Simpan file HTML ke direktori sementara
file_path = "/mnt/data/harga-membership-fithub.html"
with open(file_path, "w", encoding="utf-8") as f:
    f.write(html_content)

file_path

