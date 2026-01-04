
<head>
    <img src="">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Voting Pemilu - Kirim ke WhatsApp</title>
    <style>
        :root {
            --wa-color: #25d366;
            --wa-hover: #128c7e;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f2f5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }

        .container {
            background: white;
            width: 100%;
            max-width: 450px;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        h2 {
            text-align: center;
            color: #075e54;
            margin-bottom: 20px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            margin-bottom: 6px;
            font-weight: bold;
            color: #444;
        }

        select {
            width: 100%;
            padding: 12px;
            border: 1px solid #ccc;
            border-radius: 8px;
            font-size: 16px;
            background-color: #fff;
            outline: none;
        }

        select:focus {
            border-color: var(--wa-color);
        }

        button {
            width: 100%;
            padding: 15px;
            background-color: var(--wa-color);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 10px;
            transition: background 0.3s;
        }

        button:hover {
            background-color: var(--wa-hover);
        }

        #successMessage {
            display: none;
            margin-top: 15px;
            padding: 10px;
            background-color: #d4edda;
            color: #155724;
            text-align: center;
            border-radius: 8px;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <div class="container">
        <h2>🗳️ Form Pemilu</h2>
        <form id="votingForm">
            <div id="formInputs"></div>
            <button type="submit">Kirim Vote Anda</button>
        </form>
        <div id="successMessage">has been submit successfully</div>
    </div>

    <script>
        // --- KONFIGURASI ---
        // GANTI INI: Masukkan nomor WA tujuan Anda (Contoh: 628123456789)
        const MY_PHONE_NUMBER = "6285785218016"; 

        const candidates = [
            "Vincent Jap", "Richard", "Andreas", "Aulia", 
            "Charrisa", "Darren", "Johannes", "Graceland", "Jason"
        ];

        const positions = [
            { id: "ketua", label: "Calon Ketua" },
            { id: "wakil", label: "Calon Wakil Ketua" },
            { id: "tim_it", label: "Tim IT" },
            { id: "knight", label: "Knight of Rin" },
            { id: "resepsionis", label: "Resepsionis" }
        ];

        // --- RENDER FORM ---
        const formContainer = document.getElementById('formInputs');
        positions.forEach(pos => {
            const wrapper = document.createElement('div');
            wrapper.className = 'form-group';
            wrapper.innerHTML = `
                <label for="${pos.id}">${pos.label}</label>
                <select id="${pos.id}" required>
                    <option value="" disabled selected>-- Pilih Kandidat --</option>
                    ${candidates.map(c => `<option value="${c}">${c}</option>`).join('')}
                </select>
            `;
            formContainer.appendChild(wrapper);
        });

        // --- SUBMIT LOGIC ---
        document.getElementById('votingForm').addEventListener('submit', function(e) {
            e.preventDefault();

            const ketua = document.getElementById('ketua').value;
            const wakil = document.getElementById('wakil').value;
            const it = document.getElementById('tim_it').value;
            const knight = document.getElementById('knight').value;
            const resepsionis = document.getElementById('resepsionis').value;

            // Pesan diformat tanpa tulisan "Dikirim dari Web Voting"
            const text = `*INI PILIHAN SAYA*%0A` +
                         `----------------------------%0A` +
                         `*Ketua:* ${ketua}%0A` +
                         `*Wakil:* ${wakil}%0A` +
                         `*Tim IT:* ${it}%0A` +
                         `*Knight:* ${knight}%0A` +
                         `*Resepsionis:* ${resepsionis}%0A` +
                         `----------------------------`;

            // Kirim ke WhatsApp (Membuka aplikasi WhatsApp)
            const waUrl = `https://api.whatsapp.com/send?phone=${MY_PHONE_NUMBER}&text=${text}`;
            
            // Menampilkan pesan sukses sejenak
            const successMsg = document.getElementById('successMessage');
            successMsg.style.display = 'block';

            // Eksekusi pengiriman (Redirect)
            window.location.href = waUrl;

            // Reset form
            this.reset();
            
            setTimeout(() => { successMsg.style.display = 'none'; }, 5000);
        });
    </script>
</body>
