<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa itu sistem tertanam?", "id": "Sistem komputer dengan fungsi spesifik." },
  { "en": "Contoh sistem tertanam?", "id": "Microwave, AC, mesin cuci." },
  { "en": "Komponen utama sistem tertanam?", "id": "Mikrokontroler atau mikroprosesor." },
  { "en": "Ciri utama sistem tertanam?", "id": "Memiliki tugas yang didedikasikan." },
  { "en": "Sistem tertanam seringkali bersifat?", "id": "Real-time." },
  { "en": "Apa itu sistem 'real-time'?", "id": "Sistem dengan batasan waktu respon." },
  { "en": "Apa itu mikrokontroler (MCU)?", "id": "Komputer kecil dalam satu chip." },
  { "en": "Singkatan MCU (Microcontroller Unit)?", "id": "Microcontroller Unit." },
  { "en": "Apa itu mikroprosesor (MPU)?", "id": "Unit pemroses sentral (CPU)." },
  { "en": "Singkatan MPU (Microprocessor Unit)?", "id": "Microprocessor Unit." },
  { "en": "Perbedaan utama MPU dan MCU?", "id": "MCU memiliki RAM, ROM, periferal." },
  { "en": "Apa itu 'System on a Chip' (SoC)?", "id": "Sistem lengkap dalam satu chip." },
  { "en": "Singkatan SoC (System on a Chip)?", "id": "System on a Chip." },
  { "en": "Contoh SoC (System on a Chip)?", "id": "Prosesor smartphone." },
  { "en": "Apa itu periferal?", "id": "Modul fungsional di luar CPU." },
  { "en": "Contoh periferal pada MCU?", "id": "Timer, ADC, GPIO, UART." },
  { "en": "Singkatan CPU (Central Processing Unit)?", "id": "Central Processing Unit." },
  { "en": "Apa itu memori?", "id": "Tempat menyimpan instruksi dan data." },
  { "en": "Dua jenis memori utama?", "id": "Volatile dan non-volatile." },
  { "en": "Apa itu memori 'volatile'?", "id": "Data hilang saat daya mati." },
  { "en": "Contoh memori 'volatile'?", "id": "RAM (Random-Access Memory)." },
  { "en": "Singkatan RAM (Random-Access Memory)?", "id": "Random-Access Memory." },
  { "en": "Apa itu memori 'non-volatile'?", "id": "Data tetap ada tanpa daya." },
  { "en": "Contoh memori 'non-volatile'?", "id": "ROM, Flash." },
  { "en": "Singkatan ROM (Read-Only Memory)?", "id": "Read-Only Memory." },
  { "en": "Program atau 'firmware' disimpan di?", "id": "Memori non-volatile (Flash/ROM)." },
  { "en": "Variabel sementara disimpan di?", "id": "Memori volatile (RAM)." },
  { "en": "Apa itu 'firmware'?", "id": "Software yang tertanam di hardware." },
  { "en": "Apa itu 'General-Purpose Input/Output' (GPIO)?", "id": "Pin digital serbaguna." },
  { "en": "Singkatan GPIO (General-Purpose Input/Output)?", "id": "General-Purpose Input/Output." },
  { "en": "Fungsi GPIO (General-Purpose Input/Output)?", "id": "Membaca input digital, mengontrol output." },
  { "en": "Contoh penggunaan output GPIO?", "id": "Menyalakan dan mematikan LED." },
  { "en": "Contoh penggunaan input GPIO?", "id": "Membaca status tombol (push button)." },
  { "en": "Apa itu 'timer'?", "id": "Periferal untuk pewaktuan dan pencacahan." },
  { "en": "Fungsi 'timer'?", "id": "Membangkitkan delay, mengukur waktu." },
  { "en": "Apa itu 'counter' (pencacah)?", "id": "Menghitung pulsa atau kejadian eksternal." },
  { "en": "Apa itu 'interrupt'?", "id": "Sinyal yang menginterupsi eksekusi normal." },
  { "en": "Tujuan 'interrupt'?", "id": "Menangani kejadian penting secara efisien." },
  { "en": "Kode yang dijalankan saat 'interrupt'?", "id": "Interrupt Service Routine (ISR)." },
  { "en": "Singkatan ISR (Interrupt Service Routine)?", "id": "Interrupt Service Routine." },
  { "en": "Apa itu 'polling'?", "id": "Memeriksa status secara berulang-ulang." },
  { "en": "Mana yang lebih efisien, 'interrupt' atau 'polling'?", "id": "Interrupt." },
  { "en": "Apa itu 'watchdog timer' (WDT)?", "id": "Timer untuk mereset sistem jika hang." },
  { "en": "Singkatan WDT (Watchdog Timer)?", "id": "Watchdog Timer." },
  { "en": "Apa itu ADC (Analog-to-Digital Converter)?", "id": "Mengubah sinyal analog ke digital." },
  { "en": "Singkatan ADC (Analog-to-Digital Converter)?", "id": "Analog-to-Digital Converter." },
  { "en": "Apa itu DAC (Digital-to-Analog Converter)?", "id": "Mengubah sinyal digital ke analog." },
  { "en": "Singkatan DAC (Digital-to-Analog Converter)?", "id": "Digital-to-Analog Converter." },
  { "en": "Apa itu 'Pulse-Width Modulation' (PWM)?", "id": "Teknik memodulasi lebar pulsa." },
  { "en": "Singkatan PWM (Pulse-Width Modulation)?", "id": "Pulse-Width Modulation." },
  { "en": "Aplikasi PWM (Pulse-Width Modulation)?", "id": "Kontrol kecerahan LED, kecepatan motor." },
  { "en": "Apa itu 'duty cycle'?", "id": "Rasio waktu nyala (on) pulsa." },
  { "en": "Apa itu komunikasi serial?", "id": "Mengirim data bit per bit." },
  { "en": "Apa itu komunikasi paralel?", "id": "Mengirim beberapa bit secara bersamaan." },
  { "en": "Mana yang lebih umum saat ini?", "id": "Komunikasi serial." },
  { "en": "Protokol komunikasi serial yang umum?", "id": "UART, I2C, SPI." },
  { "en": "Singkatan UART (Universal Asynchronous Receiver-Transmitter)?", "id": "Universal Asynchronous Receiver-Transmitter." },
  { "en": "Sifat komunikasi UART (Universal Asynchronous Receiver-Transmitter)?", "id": "Asinkron." },
  { "en": "Singkatan I2C (Inter-Integrated Circuit)?", "id": "Inter-Integrated Circuit." },
  { "en": "Bus I2C (Inter-Integrated Circuit) menggunakan berapa kabel?", "id": "Dua kabel (SDA dan SCL)." },
  { "en": "Singkatan SPI (Serial Peripheral Interface)?", "id": "Serial Peripheral Interface." },
  { "en": "Bus SPI (Serial Peripheral Interface) bersifat?", "id": "Sinkron dan full-duplex." },
  { "en": "Apa itu 'bus'?", "id": "Jalur komunikasi bersama." },
  { "en": "Arsitektur prosesor yang umum?", "id": "von Neumann dan Harvard." },
  { "en": "Ciri arsitektur Harvard?", "id": "Memisahkan memori program dan data." },
  { "en": "Ciri arsitektur von Neumann?", "id": "Menggabungkan memori program dan data." },
  { "en": "Kebanyakan MCU (Microcontroller Unit) menggunakan arsitektur?", "id": "Harvard." },
  { "en": "Apa itu 'instruction set'?", "id": "Kumpulan perintah yang dimengerti prosesor." },
  { "en": "Dua jenis utama 'instruction set'?", "id": "RISC dan CISC." },
  { "en": "Singkatan RISC (Reduced Instruction Set Computer)?", "id": "Reduced Instruction Set Computer." },
  { "en": "Singkatan CISC (Complex Instruction Set Computer)?", "id": "Complex Instruction Set Computer." },
  { "en": "Contoh arsitektur RISC?", "id": "ARM, MIPS, RISC-V." },
  { "en": "Singkatan ARM (Advanced RISC Machine)?", "id": "Advanced RISC Machine." },
  { "en": "Contoh arsitektur CISC?", "id": "Intel x86." },
  { "en": "Apa itu 'cross-compiler'?", "id": "Compiler yang berjalan di satu platform." },
  { "en": "Target 'cross-compiler'?", "id": "Menghasilkan kode untuk platform lain." },
  { "en": "Apa itu 'Integrated Development Environment' (IDE)?", "id": "Lingkungan pengembangan perangkat lunak terpadu." },
  { "en": "Singkatan IDE (Integrated Development Environment)?", "id": "Integrated Development Environment." },
  { "en": "Contoh IDE (Integrated Development Environment) sistem tertanam?", "id": "Arduino IDE, PlatformIO, Keil." },
  { "en": "Apa itu 'debugger'?", "id": "Alat untuk mencari dan memperbaiki bug." },
  { "en": "Apa itu 'in-circuit debugger' (ICD)?", "id": "Debugger hardware yang terhubung ke target." },
  { "en": "Singkatan ICD (In-Circuit Debugger)?", "id": "In-Circuit Debugger." },
  { "en": "Antarmuka debug yang umum?", "id": "JTAG, SWD." },
  { "en": "Singkatan JTAG (Joint Test Action Group)?", "id": "Joint Test Action Group." },
  { "en": "Singkatan SWD (Serial Wire Debug)?", "id": "Serial Wire Debug." },
  { "en": "Apa itu 'breakpoint'?", "id": "Titik berhenti sementara saat debugging." },
  { "en": "Apa itu 'bootloader'?", "id": "Program kecil untuk memuat program utama." },
  { "en": "Fungsi 'bootloader' pada Arduino?", "id": "Memungkinkan upload kode via USB." },
  { "en": "Apa itu 'real-time operating system' (RTOS)?", "id": "Sistem operasi untuk aplikasi real-time." },
  { "en": "Singkatan RTOS (Real-Time Operating System)?", "id": "Real-Time Operating System." },
  { "en": "Fungsi RTOS (Real-Time Operating System)?", "id": "Mengelola task dan penjadwalan." },
  { "en": "Apa itu 'task' atau 'thread'?", "id": "Potongan kode yang berjalan independen." },
  { "en": "Apa itu 'scheduler'?", "id": "Bagian RTOS yang memilih task." },
  { "en": "Apa itu 'preemptive scheduling'?", "id": "Scheduler bisa menginterupsi task." },
  { "en": "Sistem tertanam tanpa OS disebut?", "id": "Bare-metal." },
  { "en": "Apa itu 'power consumption'?", "id": "Jumlah daya yang digunakan sistem." },
  { "en": "Mengapa 'power consumption' penting?", "id": "Untuk perangkat bertenaga baterai." },
  { "en": "Mode daya rendah pada MCU?", "id": "Sleep mode, deep sleep mode." },
  { "en": "Apa itu sensor?", "id": "Mengubah besaran fisik menjadi sinyal listrik." },
  { "en": "Apa itu aktuator?", "id": "Mengubah sinyal listrik menjadi aksi fisik." },
  { "en": "Contoh sensor dalam sistem tertanam?", "id": "Sensor suhu, cahaya, tekanan." },
  { "en": "Contoh aktuator dalam sistem tertanam?", "id": "Motor, solenoid, buzzer." },
  { "en": "Apa itu 'transceiver'?", "id": "Perangkat transmitter dan receiver." },
  { "en": "Contoh 'transceiver'?", "id": "Modul Wi-Fi, Bluetooth, LoRa." },
  { "en": "Apa itu 'human-machine interface' (HMI)?", "id": "Antarmuka antara manusia dan mesin." },
  { "en": "Singkatan HMI (Human-Machine Interface)?", "id": "Human-Machine Interface." },
  { "en": "Contoh HMI (Human-Machine Interface)?", "id": "Layar sentuh, tombol, LED." },
  { "en": "Singkatan LED (Light Emitting Diode)?", "id": "Light Emitting Diode." },
  { "en": "Apa itu 'board support package' (BSP)?", "id": "Software pendukung untuk hardware spesifik." },
  { "en": "Singkatan BSP (Board Support Package)?", "id": "Board Support Package." },
  { "en": "Apa itu 'toolchain'?", "id": "Kumpulan alat pemrograman (compiler, debugger)." },
  { "en": "Apa itu 'linker'?", "id": "Menggabungkan file objek menjadi file eksekusi." },
  { "en": "Apa itu 'assembler'?", "id": "Mengubah kode assembly menjadi kode mesin." },
  { "en": "Bahasa pemrograman level rendah?", "id": "Assembly." },
  { "en": "Bahasa pemrograman level tinggi populer?", "id": "C dan C++." },
  { "en": "Mengapa C/C++ populer?", "id": "Efisien dan kontrol hardware langsung." },
  { "en": "Apa itu 'register' prosesor?", "id": "Lokasi penyimpanan internal CPU super cepat." },
  { "en": "Apa itu 'program counter' (PC)?", "id": "Register penyimpan alamat instruksi berikutnya." },
  { "en": "Singkatan PC (Program Counter)?", "id": "Program Counter." },
  { "en": "Apa itu 'stack'?", "id": "Area memori untuk variabel lokal." },
  { "en": "Apa itu 'heap'?", "id": "Area memori untuk alokasi dinamis." },
  { "en": "Apa itu 'stack overflow'?", "id": "Stack melebihi area memori yang dialokasikan." },
  { "en": "Apa itu 'memory leak'?", "id": "Memori heap tidak dibebaskan." },
  { "en": "Bahasa yang rentan 'memory leak'?", "id": "C/C++ (manajemen memori manual)." },
  { "en": "Apa itu 'pointer'?", "id": "Variabel yang menyimpan alamat memori." },
  { "en": "Apa itu 'bit manipulation'?", "id": "Operasi langsung pada level bit." },
  { "en": "Operator bitwise AND (&) digunakan untuk?", "id": "Melakukan masking atau clear bit." },
  { "en": "Operator bitwise OR (|) digunakan untuk?", "id": "Melakukan set bit." },
  { "en": "Operator bitwise XOR (^) digunakan untuk?", "id": "Membalik (toggle) bit." },
  { "en": "Operator bitwise NOT (~) digunakan untuk?", "id": "Membalik semua bit (inversi)." },
  { "en": "Operator 'left shift' (<<)?", "id": "Menggeser bit ke kiri (kali 2)." },
  { "en": "Operator 'right shift' (>>)?", "id": "Menggeser bit ke kanan (bagi 2)." },
  { "en": "Apa itu 'endianness'?", "id": "Urutan byte dalam memori." },
  { "en": "Jenis 'endianness'?", "id": "Big-endian dan little-endian." },
  { "en": "Apa itu 'big-endian'?", "id": "Byte paling signifikan disimpan pertama." },
  { "en": "Apa itu 'little-endian'?", "id": "Byte paling tidak signifikan disimpan pertama." },
  { "en": "Apa itu 'memory-mapped I/O'?", "id": "Mengakses periferal seperti mengakses memori." },
  { "en": "Singkatan I/O (Input/Output)?", "id": "Input/Output." },
  { "en": "Apa itu 'direct memory access' (DMA)?", "id": "Transfer data tanpa melibatkan CPU." },
  { "en": "Singkatan DMA (Direct Memory Access)?", "id": "Direct Memory Access." },
  { "en": "Keuntungan DMA (Direct Memory Access)?", "id": "Sangat efisien, membebaskan CPU." },
  { "en": "Apa itu 'bus'?", "id": "Jalur komunikasi bersama." },
  { "en": "Jenis 'bus' pada MCU?", "id": "Bus alamat, data, dan kontrol." },
  { "en": "Apa itu 'clock signal'?", "id": "Sinyal periodik untuk sinkronisasi." },
  { "en": "Satuan 'clock signal'?", "id": "Hertz (Hz)." },
  { "en": "Kecepatan clock lebih tinggi berarti?", "id": "Eksekusi instruksi lebih cepat." },
  { "en": "Apa itu 'crystal oscillator'?", "id": "Komponen penghasil sinyal clock stabil." },
  { "en": "Apa itu 'brown-out detection' (BOD)?", "id": "Mendeteksi jika tegangan suplai turun." },
  { "en": "Singkatan BOD (Brown-Out Detection)?", "id": "Brown-Out Detection." },
  { "en": "Apa itu 'power-on reset' (POR)?", "id": "Sirkuit pereset otomatis saat daya menyala." },
  { "en": "Singkatan POR (Power-On Reset)?", "id": "Power-On Reset." },
  { "en": "Apa itu 'form factor'?", "id": "Ukuran dan bentuk fisik perangkat." },
  { "en": "Contoh 'development board'?", "id": "Arduino, Raspberry Pi, ESP32." },
  { "en": "Apa itu 'Arduino'?", "id": "Platform prototyping elektronik open-source." },
  { "en": "Apa itu 'Raspberry Pi'?", "id": "Komputer papan tunggal (single-board computer)." },
  { "en": "Perbedaan Arduino dan Raspberry Pi?", "id": "Mikrokontroler vs. mikroprosesor." },
  { "en": "Apa itu 'shield' atau 'hat'?", "id": "Papan ekspansi untuk development board." },
  { "en": "Apa itu 'breadboard'?", "id": "Papan untuk merangkai sirkuit sementara." },
  { "en": "Apa itu 'jumper wire'?", "id": "Kabel untuk koneksi di breadboard." },
  { "en": "Apa itu 'logic level'?", "id": "Tegangan yang merepresentasikan logika 0/1." },
  { "en": "Contoh 'logic level'?", "id": "5V TTL, 3.3V LVCMOS." },
  { "en": "Singkatan TTL (Transistor-Transistor Logic)?", "id": "Transistor-Transistor Logic." },
  { "en": "Apa itu 'logic level shifter'?", "id": "Sirkuit pengubah level logika." },
  { "en": "Apa itu 'pull-up resistor'?", "id": "Resistor ke VCC untuk state default." },
  { "en": "Apa itu 'pull-down resistor'?", "id": "Resistor ke Ground untuk state default." },
  { "en": "Tujuan 'pull-up'/'pull-down'?", "id": "Menghindari state 'floating' pada input." },
  { "en": "Apa itu 'floating' state?", "id": "Kondisi input yang tidak terdefinisi." },
  { "en": "Apa itu 'open-drain' output?", "id": "Output yang hanya bisa menarik ke ground." },
  { "en": "Output 'open-drain' membutuhkan?", "id": "Pull-up resistor eksternal." },
  { "en": "Apa itu 'debounce'?", "id": "Menghilangkan pantulan sinyal dari saklar." },
  { "en": "Apa itu 'mutex' (mutual exclusion)?", "id": "Mekanisme untuk melindungi sumber daya bersama." },
  { "en": "Apa itu 'semaphore'?", "id": "Mekanisme sinkronisasi antar task." },
  { "en": "Apa itu 'deadlock'?", "id": "Kondisi dua atau lebih task saling menunggu." },
  { "en": "Apa itu 'race condition'?", "id": "Output bergantung pada urutan eksekusi." },
  { "en": "Apa itu 'profiling'?", "id": "Menganalisis performa dan penggunaan sumber daya." },
  { "en": "Apa itu 'optimization'?", "id": "Proses membuat kode lebih efisien." },
  { "en": "Jenis 'optimization'?", "id": "Ukuran kode, kecepatan, konsumsi daya." },
  { "en": "Apa itu 'inline function'?", "id": "Fungsi yang kodenya disalin langsung." },
  { "en": "Apa itu 'volatile' keyword di C?", "id": "Mencegah optimisasi pada variabel." },
  { "en": "Kapan 'volatile' digunakan?", "id": "Variabel yang bisa diubah oleh interrupt." },
  { "en": "Apa itu 'static' keyword di C?", "id": "Variabel dengan lifetime sepanjang program." },
  { "en": "Apa itu 'embedded Linux'?", "id": "Sistem operasi Linux untuk sistem tertanam." },
  { "en": "Apa itu 'Android'?", "id": "Sistem operasi berbasis kernel Linux." },
  { "en": "Apa itu 'Internet of Things' (IoT)?", "id": "Jaringan perangkat yang saling terhubung." },
  { "en": "Singkatan IoT (Internet of Things)?", "id": "Internet of Things." },
  { "en": "Sistem tertanam adalah inti dari?", "id": "Perangkat IoT (Internet of Things)." },
  { "en": "Apa itu 'edge computing'?", "id": "Komputasi yang dilakukan dekat sumber data." },
  { "en": "Apa itu 'cloud computing'?", "id": "Komputasi yang dilakukan di server remote." },
  { "en": "Apa itu 'firmware update'?", "id": "Proses memperbarui software di perangkat." },
  { "en": "Metode 'firmware update'?", "id": "Kabel (USB) atau nirkabel (OTA)." },
  { "en": "Singkatan OTA (Over-the-Air)?", "id": "Over-the-Air." },
  { "en": "Apa itu 'security' dalam sistem tertanam?", "id": "Proteksi terhadap serangan dan akses ilegal." },
  { "en": "Apa itu 'secure boot'?", "id": "Memastikan hanya software terpercaya yang dimuat." },
  { "en": "Apa itu 'baud rate'?", "id": "Kecepatan transfer simbol per detik." },
  { "en": "'Start bit' pada UART (Universal Asynchronous Receiver-Transmitter)?", "id": "Menandakan awal dari sebuah frame data." },
  { "en": "'Stop bit' pada UART (Universal Asynchronous Receiver-Transmitter)?", "id": "Menandakan akhir dari sebuah frame data." },
  { "en": "Apa itu 'parity bit'?", "id": "Bit untuk deteksi error sederhana." },
  { "en": "Jenis 'parity'?", "id": "Ganjil (odd) dan genap (even)." },
  { "en": "Pada I2C (Inter-Integrated Circuit), siapa yang memulai komunikasi?", "id": "Perangkat master." },
  { "en": "Apa itu 'address' pada I2C (Inter-Integrated Circuit)?", "id": "Alamat unik dari perangkat slave." },
  { "en": "Sinyal ACK pada I2C (Inter-Integrated Circuit)?", "id": "Sinyal acknowledge (pengakuan)." },
  { "en": "Peran 'master' pada SPI (Serial Peripheral Interface)?", "id": "Menghasilkan sinyal clock." },
  { "en": "Jalur SS pada SPI (Serial Peripheral Interface)?", "id": "Slave Select, untuk memilih slave." },
  { "en": "Apa itu CAN (Controller Area Network) bus?", "id": "Bus komunikasi untuk otomotif dan industri." },
  { "en": "Singkatan CAN (Controller Area Network)?", "id": "Controller Area Network." },
  { "en": "Kelebihan CAN (Controller Area Network)?", "id": "Sangat andal dan tahan noise." },
  { "en": "Apa itu LIN (Local Interconnect Network) bus?", "id": "Bus serial biaya rendah." },
  { "en": "Singkatan LIN (Local Interconnect Network)?", "id": "Local Interconnect Network." },
  { "en": "Apa itu Ethernet?", "id": "Standar jaringan kabel yang umum." },
  { "en": "Apa itu 'task priority'?", "id": "Tingkat kepentingan sebuah task." },
  { "en": "Apa itu 'priority inversion'?", "id": "Task prioritas rendah menahan task tinggi." },
  { "en": "Solusi untuk 'priority inversion'?", "id": "Priority inheritance." },
  { "en": "Apa itu 'message queue'?", "id": "Mekanisme komunikasi antar task." },
  { "en": "Apa itu 'context switch'?", "id": "Proses mengganti task yang sedang berjalan." },
  { "en": "Apa itu 'tick' RTOS?", "id": "Satuan waktu dasar dari scheduler." },
  { "en": "Apa itu 'kernel'?", "id": "Inti dari sebuah sistem operasi." },
  { "en": "Apa itu 'critical section'?", "id": "Bagian kode yang mengakses sumber daya bersama." },
  { "en": "Bagaimana melindungi 'critical section'?", "id": "Menggunakan mutex atau menonaktifkan interrupt." },
  { "en": "Apa itu 'reentrant function'?", "id": "Fungsi yang aman dipanggil serentak." },
  { "en": "Apa peran DSP (Digital Signal Processing)?", "id": "Memproses sinyal dari dunia nyata." },
  { "en": "Singkatan DSP (Digital Signal Processing)?", "id": "Digital Signal Processing." },
  { "en": "Operasi dasar DSP (Digital Signal Processing)?", "id": "Filtering, FFT." },
  { "en": "Singkatan FFT (Fast Fourier Transform)?", "id": "Fast Fourier Transform." },
  { "en": "Apa itu MAC (Multiply-Accumulate) unit?", "id": "Hardware untuk percepatan operasi DSP." },
  { "en": "Singkatan MAC (Multiply-Accumulate)?", "id": "Multiply-Accumulate." },
  { "en": "Apa itu 'finite impulse response' (FIR) filter?", "id": "Filter digital non-rekursif." },
  { "en": "Singkatan FIR (Finite Impulse Response)?", "id": "Finite Impulse Response." },
  { "en": "Apa itu 'infinite impulse response' (IIR) filter?", "id": "Filter digital rekursif." },
  { "en": "Singkatan IIR (Infinite Impulse Response)?", "id": "Infinite Impulse Response." },
  { "en": "Mana yang fasanya linear, FIR atau IIR?", "id": "FIR (Finite Impulse Response)." },
  { "en": "Apa itu 'clock gating'?", "id": "Mematikan clock pada modul tak terpakai." },
  { "en": "Tujuan 'clock gating'?", "id": "Mengurangi konsumsi daya dinamis." },
  { "en": "Apa itu 'power gating'?", "id": "Mematikan daya pada modul tak terpakai." },
  { "en": "Apa itu 'race-to-idle'?", "id": "Cepat selesaikan tugas lalu tidur." },
  { "en": "Apa itu 'dynamic voltage scaling'?", "id": "Menyesuaikan tegangan kerja secara dinamis." },
  { "en": "Apa itu 'dynamic frequency scaling'?", "id": "Menyesuaikan frekuensi clock secara dinamis." },
  { "en": "Apa itu 'unit testing'?", "id": "Pengetesan unit software terkecil." },
  { "en": "Apa itu 'integration testing'?", "id": "Pengetesan interaksi antar unit software." },
  { "en": "Apa itu 'system testing'?", "id": "Pengetesan sistem secara keseluruhan." },
  { "en": "Apa itu 'regression testing'?", "id": "Memastikan perubahan tidak merusak fitur lama." },
  { "en": "Apa itu 'hardware-in-the-loop' (HIL) testing?", "id": "Simulasi yang melibatkan hardware nyata." },
  { "en": "Singkatan HIL (Hardware-in-the-Loop)?", "id": "Hardware-in-the-Loop." },
  { "en": "Apa itu 'code coverage'?", "id": "Metrik seberapa banyak kode yang dites." },
  { "en": "Apa itu 'static analysis'?", "id": "Analisis kode tanpa menjalankannya." },
  { "en": "Apa itu 'dynamic analysis'?", "id": "Analisis kode saat sedang berjalan." },
  { "en": "Apa itu 'emulator'?", "id": "Meniru perilaku hardware dengan software." },
  { "en": "Apa itu 'simulator'?", "id": "Meniru sistem dengan model matematis." },
  { "en": "Perbedaan 'emulator' dan 'simulator'?", "id": "Emulator meniru hardware, simulator meniru model." },
  { "en": "Apa itu 'git'?", "id": "Sistem kontrol versi terdistribusi." },
  { "en": "Fungsi 'git'?", "id": "Melacak perubahan pada source code." },
  { "en": "Apa itu 'repository'?", "id": "Penyimpanan untuk proyek 'git'." },
  { "en": "Apa itu 'commit'?", "id": "Menyimpan snapshot perubahan." },
  { "en": "Apa itu 'branch'?", "id": "Garis pengembangan independen." },
  { "en": "Apa itu 'merge'?", "id": "Menggabungkan perubahan dari branch berbeda." },
  { "en": "Apa itu 'schematic capture'?", "id": "Proses menggambar skematik sirkuit." },
  { "en": "Apa itu 'PCB (Printed Circuit Board)' layout?", "id": "Proses mendesain tata letak PCB." },
  { "en": "Singkatan PCB (Printed Circuit Board)?", "id": "Printed Circuit Board." },
  { "en": "Apa itu 'gerber file'?", "id": "Format file standar untuk manufaktur PCB." },
  { "en": "Apa itu 'bill of materials' (BOM)?", "id": "Daftar semua komponen dalam desain." },
  { "en": "Singkatan BOM (Bill of Materials)?", "id": "Bill of Materials." },
  { "en": "Apa itu 'pick-and-place' machine?", "id": "Mesin untuk menempatkan komponen SMT." },
  { "en": "Singkatan SMT (Surface-Mount Technology)?", "id": "Surface-Mount Technology." },
  { "en": "Apa itu 'reflow soldering'?", "id": "Proses penyolderan untuk komponen SMT." },
  { "en": "Apa itu 'wave soldering'?", "id": "Proses penyolderan untuk komponen through-hole." },
  { "en": "Apa itu 'conformal coating'?", "id": "Lapisan pelindung tipis pada PCB." },
  { "en": "Apa itu 'potting'?", "id": "Menutup sirkuit dengan resin pelindung." },
  { "en": "Apa itu 'ingress protection' (IP) rating?", "id": "Standar proteksi terhadap debu dan air." },
  { "en": "Singkatan IP (Ingress Protection)?", "id": "Ingress Protection." },
  { "en": "Apa itu 'electromagnetic compatibility' (EMC)?", "id": "Kemampuan perangkat berfungsi tanpa gangguan." },
  { "en": "Singkatan EMC (Electromagnetic Compatibility)?", "id": "Electromagnetic Compatibility." },
  { "en": "Apa itu 'electromagnetic interference' (EMI)?", "id": "Gangguan akibat radiasi elektromagnetik." },
  { "en": "Singkatan EMI (Electromagnetic Interference)?", "id": "Electromagnetic Interference." },
  { "en": "Apa itu 'grounding'?", "id": "Menyediakan jalur referensi tegangan nol." },
  { "en": "Apa itu 'shielding'?", "id": "Menggunakan selungkup konduktif untuk memblokir EMI." },
  { "en": "Apa itu 'ferrite bead'?", "id": "Komponen untuk menekan noise frekuensi tinggi." },
  { "en": "Apa itu 'decoupling capacitor'?", "id": "Kapasitor untuk menstabilkan catu daya." },
  { "en": "Tujuan 'decoupling capacitor'?", "id": "Menyediakan arus transien frekuensi tinggi." },
  { "en": "Apa itu 'real-time clock' (RTC)?", "id": "Menjaga waktu bahkan saat daya mati." },
  { "en": "Singkatan RTC (Real-Time Clock)?", "id": "Real-Time Clock." },
  { "en": "Apa itu 'cyclic redundancy check' (CRC)?", "id": "Metode deteksi error yang andal." },
  { "en": "Singkatan CRC (Cyclic Redundancy Check)?", "id": "Cyclic Redundancy Check." },
  { "en": "Apa itu 'checksum'?", "id": "Nilai untuk memeriksa integritas data." },
  { "en": "Apa itu 'state machine'?", "id": "Model komputasi untuk perilaku sekuensial." },
  { "en": "Apa itu 'finite state machine' (FSM)?", "id": "State machine dengan jumlah state terbatas." },
  { "en": "Singkatan FSM (Finite State Machine)?", "id": "Finite State Machine." },
  { "en": "Apa itu 'state'?", "id": "Kondisi spesifik dari suatu sistem." },
  { "en": "Apa itu 'transition'?", "id": "Perpindahan dari satu state ke state lain." },
  { "en": "Apa itu 'event'?", "id": "Input atau kejadian yang memicu transisi." },
  { "en": "Mengapa biaya penting dalam sistem tertanam?", "id": "Karena diproduksi dalam jumlah massal." },
  { "en": "Apa itu 'reliability' (keandalan)?", "id": "Kemampuan sistem beroperasi tanpa gagal." },
  { "en": "Apa itu 'availability' (ketersediaan)?", "id": "Persentase waktu sistem bisa digunakan." },
  { "en": "Apa itu 'maintainability'?", "id": "Kemudahan sistem untuk dirawat/diperbaiki." },
  { "en": "Apa itu 'safety-critical system'?", "id": "Sistem yang kegagalannya membahayakan nyawa." },
  { "en": "Contoh 'safety-critical system'?", "id": "Kontrol pesawat, alat pacu jantung." },
  { "en": "Standar keamanan fungsional industri?", "id": "IEC 61508." },
  { "en": "Apa itu 'fail-safe'?", "id": "Desain yang gagal dalam mode aman." },
  { "en": "Antarmuka umum untuk kartu SD?", "id": "SPI atau SDIO." },
  { "en": "Singkatan SD (Secure Digital)?", "id": "Secure Digital." },
  { "en": "Singkatan SDIO (Secure Digital Input Output)?", "id": "Secure Digital Input Output." },
  { "en": "Antarmuka untuk layar LCD (Liquid Crystal Display) paralel?", "id": "8080 atau 6800." },
  { "en": "Apa itu 'keypad matrix scanning'?", "id": "Metode membaca banyak tombol hemat pin." },
  { "en": "Apa itu 'ghosting' pada keypad?", "id": "Penekanan tombol palsu terdeteksi." },
  { "en": "Solusi untuk 'ghosting'?", "id": "Menambahkan dioda pada setiap saklar." },
  { "en": "Apa itu 'seven-segment display'?", "id": "Display untuk menampilkan angka." },
  { "en": "Apa itu 'requirements engineering'?", "id": "Proses mendefinisikan kebutuhan sistem." },
  { "en": "Apa itu 'functional requirement'?", "id": "Kebutuhan tentang apa yang sistem lakukan." },
  { "en": "Apa itu 'non-functional requirement'?", "id": "Kebutuhan tentang bagaimana sistem bekerja." },
  { "en": "Contoh 'non-functional requirement'?", "id": "Kecepatan, keandalan, keamanan." },
  { "en": "Apa itu 'design pattern'?", "id": "Solusi umum untuk masalah desain software." },
  { "en": "Apa itu 'singleton pattern'?", "id": "Memastikan sebuah class hanya punya satu instance." },
  { "en": "Apa itu 'state pattern'?", "id": "Pola desain berbasis state machine." },
  { "en": "Apa itu 'observer pattern'?", "id": "Objek memberitahu pengamat tentang perubahan." },
  { "en": "Apa itu 'spaghetti code'?", "id": "Kode yang alurnya sangat sulit diikuti." },
  { "en": "Apa itu 'refactoring'?", "id": "Memperbaiki struktur kode tanpa mengubah fungsi." },
  { "en": "Apa itu 'cryptography'?", "id": "Ilmu dan seni mengamankan informasi." },
  { "en": "Apa itu 'encryption' (enkripsi)?", "id": "Proses mengubah data menjadi kode rahasia." },
  { "en": "Apa itu 'decryption' (dekripsi)?", "id": "Proses mengembalikan data terenkripsi." },
  { "en": "Apa itu 'plaintext'?", "id": "Data asli sebelum enkripsi." },
  { "en": "Apa itu 'ciphertext'?", "id": "Data setelah dienkripsi." },
  { "en": "Apa itu 'key' (kunci)?", "id": "Informasi rahasia untuk enkripsi/dekripsi." },
  { "en": "Algoritma enkripsi simetris?", "id": "Menggunakan kunci yang sama." },
  { "en": "Contoh enkripsi simetris?", "id": "AES, DES." },
  { "en": "Singkatan AES (Advanced Encryption Standard)?", "id": "Advanced Encryption Standard." },
  { "en": "Algoritma enkripsi asimetris?", "id": "Menggunakan kunci publik dan privat." },
  { "en": "Contoh enkripsi asimetris?", "id": "RSA, ECC." },
  { "en": "Singkatan RSA (Rivest-Shamir-Adleman)?", "id": "Rivest-Shamir-Adleman." },
  { "en": "Apa itu 'hash function'?", "id": "Menghasilkan sidik jari data ukuran tetap." },
  { "en": "Sifat 'hash function'?", "id": "Satu arah, tahan tabrakan." },
  { "en": "Contoh 'hash function'?", "id": "SHA-256." },
  { "en": "Singkatan SHA (Secure Hash Algorithm)?", "id": "Secure Hash Algorithm." },
  { "en": "Apa itu 'secure element' (SE)?", "id": "Chip hardware khusus untuk keamanan." },
  { "en": "Apa itu 'trusted execution environment' (TEE)?", "id": "Area terisolasi di dalam prosesor." },
  { "en": "Singkatan TEE (Trusted Execution Environment)?", "id": "Trusted Execution Environment." },
  { "en": "Apa itu 'side-channel attack'?", "id": "Serangan berdasarkan informasi fisik." },
  { "en": "Contoh 'side-channel attack'?", "id": "Analisis konsumsi daya, timing." },
  { "en": "Apa itu 'buffer overflow'?", "id": "Menulis data melebihi buffer." },
  { "en": "Bahaya 'buffer overflow'?", "id": "Bisa dieksploitasi untuk eksekusi kode." },
  { "en": "Apa itu 'CAN (Controller Area Network)' bus arbitration?", "id": "Proses menentukan prioritas pesan." },
  { "en": "Prinsip 'arbitration' CAN (Controller Area Network)?", "id": "ID pesan lebih rendah menang." },
  { "en": "Apa itu 'bit stuffing'?", "id": "Menyisipkan bit untuk sinkronisasi." },
  { "en": "Apa itu 'RTOS (Real-Time Operating System)' kernel?", "id": "Inti dari RTOS." },
  { "en": "Apa itu 'task control block' (TCB)?", "id": "Struktur data penyimpan konteks task." },
  { "en": "Singkatan TCB (Task Control Block)?", "id": "Task Control Block." },
  { "en": "Apa itu 'yield' dalam RTOS?", "id": "Task menyerahkan sisa waktunya." },
  { "en": "Apa itu 'inter-task communication' (ITC)?", "id": "Komunikasi antara task-task." },
  { "en": "Singkatan ITC (Inter-Task Communication)?", "id": "Inter-Task Communication." },
  { "en": "Mekanisme ITC (Inter-Task Communication)?", "id": "Queue, semaphore, event flag." },
  { "en": "Apa itu 'event flag'?", "id": "Mekanisme sinkronisasi berbasis kejadian." },
  { "en": "Apa itu 'memory protection unit' (MPU)?", "id": "Hardware untuk proteksi memori." },
  { "en": "Singkatan MPU (Memory Protection Unit)?", "id": "Memory Protection Unit." },
  { "en": "Fungsi MPU (Memory Protection Unit)?", "id": "Mencegah satu task merusak task lain." },
  { "en": "Apa itu 'hard real-time'?", "id": "Deadline yang tidak boleh terlewat." },
  { "en": "Apa itu 'soft real-time'?", "id": "Kelewatan deadline dapat ditoleransi." },
  { "en": "Apa itu 'latency'?", "id": "Waktu tunda respon sistem." },
  { "en": "Apa itu 'jitter'?", "id": "Variasi pada latency atau timing." },
  { "en": "Apa itu 'bare-metal' programming?", "id": "Pemrograman tanpa sistem operasi." },
  { "en": "Keuntungan 'bare-metal'?", "id": "Kontrol penuh, overhead minimum." },
  { "en": "Kelemahan 'bare-metal'?", "id": "Lebih kompleks untuk dikelola." },
  { "en": "Apa itu 'hardware abstraction layer' (HAL)?", "id": "Lapisan software pemisah aplikasi dan hardware." },
  { "en": "Singkatan HAL (Hardware Abstraction Layer)?", "id": "Hardware Abstraction Layer." },
  { "en": "Tujuan HAL (Hardware Abstraction Layer)?", "id": "Memudahkan portabilitas kode." },
  { "en": "Apa itu 'device driver'?", "id": "Software yang mengontrol perangkat keras." },
  { "en": "Apa itu 'digital twin'?", "id": "Model virtual dari sistem fisik." },
  { "en": "Apa itu 'model-based design' (MBD)?", "id": "Desain berdasarkan model sistem." },
  { "en": "Singkatan MBD (Model-Based Design)?", "id": "Model-Based Design." },
  { "en": "Contoh alat MBD (Model-Based Design)?", "id": "MATLAB/Simulink." },
  { "en": "Apa itu 'code generation'?", "id": "Menghasilkan source code secara otomatis." },
  { "en": "Apa itu 'build system'?", "id": "Alat untuk mengkompilasi dan me-link proyek." },
  { "en": "Contoh 'build system'?", "id": "Make, CMake." },
  { "en": "Apa itu 'makefile'?", "id": "File konfigurasi untuk 'make'." },
  { "en": "Apa itu 'binary file'?", "id": "File yang berisi kode mesin." },
  { "en": "Contoh format 'binary file'?", "id": ".hex, .bin, .elf." },
  { "en": "Apa itu 'flashing'?", "id": "Proses memprogram memori non-volatile." },
  { "en": "Alat untuk 'flashing'?", "id": "Programmer atau debugger." },
  { "en": "Apa itu 'brick'?", "id": "Perangkat yang rusak total akibat 'flashing'." },
  { "en": "Apa itu 'power analysis'?", "id": "Menganalisis konsumsi daya sistem." },
  { "en": "Apa itu 'GPIO (General-Purpose Input/Output)' toggle?", "id": "Mengubah state pin output." },
  { "en": "Apa itu 'analog comparator'?", "id": "Periferal MCU pembanding sinyal analog." },
  { "en": "Apa itu 'temperature sensor' on-chip?", "id": "Sensor suhu yang terintegrasi di MCU." },
  { "en": "Apa itu 'USB (Universal Serial Bus)' On-The-Go?", "id": "Perangkat bisa jadi host atau device." },
  { "en": "Singkatan USB (Universal Serial Bus) OTG (On-The-Go)?", "id": "Universal Serial Bus On-The-Go." },
  { "en": "Apa lawan dari 'volatile memory'?", "id": "Non-volatile memory." },
  { "en": "Apa lawan dari 'big-endian'?", "id": "Little-endian." },
  { "en": "Mengapa 'interrupt' lebih efisien dari 'polling'?", "id": "CPU bisa melakukan tugas lain." },
  { "en": "Apa perbedaan utama MCU dan SoC?", "id": "SoC lebih kompleks, sering berbasis MPU." },
  { "en": "Apa itu 'R-2R ladder' DAC (Digital-to-Analog Converter)?", "id": "Arsitektur DAC menggunakan jaringan resistor." },
  { "en": "Apa itu 'string' DAC (Digital-to-Analog Converter)?", "id": "DAC yang menggunakan rantai pembagi tegangan." },
  { "en": "Apa itu 'capture/compare' unit?", "id": "Periferal timer untuk menangkap/menghasilkan event." },
  { "en": "Fungsi 'capture mode'?", "id": "Merekam waktu saat sinyal input berubah." },
  { "en": "Fungsi 'compare mode'?", "id": "Menghasilkan output saat counter mencapai nilai." },
  { "en": "Apa itu 'scheduler' RTOS?", "id": "Komponen yang mengatur eksekusi task." },
  { "en": "Apa itu 'preemptive' scheduler?", "id": "Task prioritas tinggi bisa menginterupsi." },
  { "en": "Apa itu 'cooperative' scheduler?", "id": "Task menyerahkan kontrol secara sukarela." },
  { "en": "Apa itu 'round-robin' scheduling?", "id": "Setiap task mendapat jatah waktu sama." },
  { "en": "Apa itu 'time slice' atau 'quantum'?", "id": "Jatah waktu untuk setiap task." },
  { "en": "Apa itu 'memory management unit' (MMU)?", "id": "Hardware untuk mengelola memori virtual." },
  { "en": "Singkatan MMU (Memory Management Unit)?", "id": "Memory Management Unit." },
  { "en": "Fungsi utama MMU (Memory Management Unit)?", "id": "Menerjemahkan alamat virtual ke fisik." },
  { "en": "MPU (Microprocessor Unit) biasanya memiliki?", "id": "MMU (Memory Management Unit)." },
  { "en": "MCU (Microcontroller Unit) biasanya memiliki?", "id": "MPU (Memory Protection Unit)." },
  { "en": "Apa itu 'virtual memory'?", "id": "Memori yang terlihat lebih besar dari fisik." },
  { "en": "Apa itu 'power integrity'?", "id": "Menjaga kualitas sinyal catu daya." },
  { "en": "Apa itu 'signal integrity'?", "id": "Menjaga kualitas sinyal data." },
  { "en": "Apa itu 'crosstalk'?", "id": "Interferensi antara jalur sinyal berdekatan." },
  { "en": "Apa itu 'reflection' (pantulan)?", "id": "Sinyal memantul akibat 'impedance mismatch'." },
  { "en": "Apa itu 'impedance matching'?", "id": "Menyesuaikan impedansi untuk transfer daya." },
  { "en": "Apa itu 'termination resistor'?", "id": "Resistor di ujung bus untuk matching." },
  { "en": "Apa itu 'differential pair'?", "id": "Dua jalur sinyal komplementer." },
  { "en": "Keuntungan 'differential pair'?", "id": "Tahan terhadap common-mode noise." },
  { "en": "Standar komunikasi yang menggunakan 'differential pair'?", "id": "USB, Ethernet, CAN." },
  { "en": "Apa itu 'application layer'?", "id": "Lapisan tertinggi dalam model jaringan." },
  { "en": "Apa itu 'physical layer'?", "id": "Lapisan terendah (berurusan dengan sinyal)." },
  { "en": "Apa itu 'protocol stack'?", "id": "Tumpukan lapisan protokol." },
  { "en": "Apa itu 'Bluetooth'?", "id": "Standar komunikasi nirkabel jarak pendek." },
  { "en": "Apa itu 'Bluetooth Low Energy' (BLE)?", "id": "Varian Bluetooth untuk daya rendah." },
  { "en": "Singkatan BLE (Bluetooth Low Energy)?", "id": "Bluetooth Low Energy." },
  { "en": "Aplikasi BLE (Bluetooth Low Energy)?", "id": "Perangkat IoT, wearable." },
  { "en": "Apa itu 'Wi-Fi'?", "id": "Standar jaringan nirkabel lokal (WLAN)." },
  { "en": "Singkatan WLAN (Wireless Local Area Network)?", "id": "Wireless Local Area Network." },
  { "en": "Standar IEEE untuk Wi-Fi?", "id": "IEEE 802.11." },
  { "en": "Apa itu 'Zigbee'?", "id": "Standar jaringan mesh daya rendah." },
  { "en": "Aplikasi 'Zigbee'?", "id": "Otomasi rumah, smart lighting." },
  { "en": "Apa itu 'LoRaWAN'?", "id": "Protokol jaringan area luas daya rendah." },
  { "en": "Singkatan LoRa (Long Range)?", "id": "Long Range." },
  { "en": "Aplikasi 'LoRaWAN'?", "id": "Sensor jarak jauh, smart city." },
  { "en": "Apa itu 'cellular IoT'?", "id": "IoT yang menggunakan jaringan seluler." },
  { "en": "Contoh teknologi 'cellular IoT'?", "id": "NB-IoT, LTE-M." },
  { "en": "Singkatan NB-IoT (Narrowband-IoT)?", "id": "Narrowband-IoT." },
  { "en": "Singarikatan LTE-M (Long-Term Evolution for Machines)?", "id": "Long-Term Evolution for Machines." },
  { "en": "Apa itu 'boot time'?", "id": "Waktu dari power-on hingga sistem siap." },
  { "en": "Mengapa 'boot time' penting?", "id": "Untuk respon cepat pada aplikasi kritis." },
  { "en": "Apa itu 'data logging'?", "id": "Proses merekam data dari waktu ke waktu." },
  { "en": "Apa itu 'actuator'?", "id": "Sinonim untuk aktuator." },
  { "en": "Apa itu 'sensor'?", "id": "Sinonim untuk sensor." },
  { "en": "Apa itu 'transducer'?", "id": "Perangkat pengubah satu bentuk energi." },
  { "en": "Apa itu 'motor DC (Direct Current)'?", "id": "Motor yang beroperasi dengan arus searah." },
  { "en": "Cara mengontrol kecepatan motor DC?", "id": "Menggunakan sinyal PWM." },
  { "en": "Apa itu 'H-bridge'?", "id": "Sirkuit untuk mengontrol arah putaran motor." },
  { "en": "Apa itu 'servo motor'?", "id": "Motor dengan umpan balik posisi." },
  { "en": "Apa itu 'stepper motor'?", "id": "Motor yang bergerak dalam langkah diskrit." },
  { "en": "Apa itu 'solenoid'?", "id": "Aktuator elektromagnetik linear." },
  { "en": "Apa itu 'relay'?", "id": "Saklar yang dioperasikan secara elektromagnetik." },
  { "en": "Keuntungan 'relay'?", "id": "Menyediakan isolasi listrik." },
  { "en": "Apa itu 'solid-state relay' (SSR)?", "id": "Relai tanpa bagian mekanis bergerak." },
  { "en": "Singkatan SSR (Solid-State Relay)?", "id": "Solid-State Relay." },
  { "en": "Apa itu 'printed circuit board' (PCB)?", "id": "Sinonim untuk PCB." },
  { "en": "Lapisan konduktif pada PCB terbuat dari?", "id": "Tembaga." },
  { "en": "Substrat PCB yang umum?", "id": "FR-4 (fiberglass)." },
  { "en": "Apa itu 'trace' pada PCB?", "id": "Jalur konduktif tembaga." },
  { "en": "Apa itu 'via' pada PCB?", "id": "Koneksi vertikal antar lapisan." },
  { "en": "Apa itu 'silkscreen'?", "id": "Lapisan teks dan simbol pada PCB." },
  { "en": "Apa itu 'solder mask'?", "id": "Lapisan pelindung pada PCB." },
  { "en": "Apa itu 'design for manufacturing' (DFM)?", "id": "Desain yang mempertimbangkan kemudahan produksi." },
  { "en": "Singkatan DFM (Design for Manufacturing)?", "id": "Design for Manufacturing." },
  { "en": "Apa itu 'test point'?", "id": "Titik pada PCB untuk pengetesan." },
  { "en": "Apa itu 'in-circuit test' (ICT)?", "id": "Pengetesan PCB setelah perakitan." },
  { "en": "Singkatan ICT (In-Circuit Test)?", "id": "In-Circuit Test." },
  { "en": "Apa itu 'JTAG (Joint Test Action Group)' boundary scan?", "id": "Metode testing koneksi antar IC." },
  { "en": "Apa itu 'flying probe test'?", "id": "Pengetesan PCB menggunakan probe bergerak." },
  { "en": "Apa itu 'compiler'?", "id": "Sinonim untuk compiler." },
  { "en": "Apa itu 'assembler'?", "id": "Sinonim untuk assembler." },
  { "en": "Apa itu 'linker'?", "id": "Sinonim untuk linker." },
  { "en": "Apa itu 'debugger'?", "id": "Sinonim untuk debugger." },
  { "en": "Apa itu 'cross-compiler'?", "id": "Sinonim untuk cross-compiler." },
  { "en": "Apa itu 'IDE (Integrated Development Environment)'?", "id": "Sinonim untuk IDE." },
  { "en": "Apa itu 'syntax'?", "id": "Aturan tata bahasa dari bahasa pemrograman." },
  { "en": "Apa itu 'semantics'?", "id": "Arti dari pernyataan dalam kode." },
  { "en": "Apa itu 'algorithm'?", "id": "Langkah-langkah untuk menyelesaikan masalah." },
  { "en": "Apa itu 'flowchart'?", "id": "Diagram alir untuk merepresentasikan algoritma." },
  { "en": "Apa itu 'pseudocode'?", "id": "Deskripsi informal dari algoritma." },
  { "en": "Apa itu 'version control system' (VCS)?", "id": "Sistem untuk mengelola perubahan kode." },
  { "en": "Singkatan VCS (Version Control System)?", "id": "Version Control System." },
  { "en": "Contoh VCS (Version Control System)?", "id": "Git, Subversion." },
  { "en": "Apa itu 'embedded C++'?", "id": "Subset C++ untuk sistem tertanam." },
  { "en": "Apa itu 'MicroPython'?", "id": "Implementasi Python untuk mikrokontroler." },
  { "en": "Apa itu arsitektur 'superloop'?", "id": "Loop tak hingga menjalankan semua tugas." },
  { "en": "Kelemahan arsitektur 'superloop'?", "id": "Tidak responsif, timing sulit." },
  { "en": "Apa itu arsitektur 'event-driven'?", "id": "Sistem bereaksi terhadap kejadian (event)." },
  { "en": "Apa itu 'callback function'?", "id": "Fungsi yang dipanggil saat event terjadi." },
  { "en": "Apa itu 'layering' dalam arsitektur software?", "id": "Memisahkan kode menjadi lapisan-lapisan." },
  { "en": "Contoh lapisan dalam arsitektur?", "id": "Hardware, HAL, aplikasi." },
  { "en": "Apa itu 'circular buffer'?", "id": "Struktur data antrian yang efisien." },
  { "en": "Aplikasi 'circular buffer'?", "id": "Buffer data serial (UART)." },
  { "en": "Perbedaan Flash NAND dan NOR?", "id": "Arsitektur sel dan antarmuka akses." },
  { "en": "Flash NAND cocok untuk?", "id": "Penyimpanan data massal (SSD)." },
  { "en": "Flash NOR cocok untuk?", "id": "Eksekusi kode langsung (firmware)." },
  { "en": "Apa itu 'wear leveling'?", "id": "Mendistribusikan siklus tulis di memori flash." },
  { "en": "Tujuan 'wear leveling'?", "id": "Memperpanjang umur pakai memori flash." },
  { "en": "Apa itu 'bad block management'?", "id": "Menandai dan mengabaikan blok yang rusak." },
  { "en": "Apa itu 'garbage collection' pada flash?", "id": "Proses menata ulang data." },
  { "en": "Apa itu 'trace' port?", "id": "Port untuk men-debug eksekusi real-time." },
  { "en": "Contoh 'trace' port pada ARM?", "id": "ETM, ITM." },
  { "en": "Singkatan ETM (Embedded Trace Macrocell)?", "id": "Embedded Trace Macrocell." },
  { "en": "Apa itu 'code profiler'?", "id": "Menganalisis di mana waktu dihabiskan." },
  { "en": "Apa itu 'stack analysis'?", "id": "Menganalisis penggunaan memori stack." },
  { "en": "Tujuan 'stack analysis'?", "id": "Mencegah terjadinya 'stack overflow'." },
  { "en": "Apa itu 'logic analyzer'?", "id": "Merekam dan menganalisis sinyal digital." },
  { "en": "Singkatan PMIC (Power Management Integrated Circuit)?", "id": "Power Management Integrated Circuit." },
  { "en": "Fungsi PMIC (Power Management Integrated Circuit)?", "id": "Mengelola beberapa rel daya pada SoC." },
  { "en": "Apa itu LDO (Low-Dropout Regulator)?", "id": "Regulator tegangan linear efisiensi tinggi." },
  { "en": "Singkatan LDO (Low-Dropout Regulator)?", "id": "Low-Dropout Regulator." },
  { "en": "Kelebihan LDO (Low-Dropout Regulator)?", "id": "Noise rendah, sirkuit sederhana." },
  { "en": "Kelemahan LDO (Low-Dropout Regulator)?", "id": "Efisiensi rendah jika V_in >> V_out." },
  { "en": "Apa itu 'switching regulator'?", "id": "Regulator DC-DC berbasis saklar." },
  { "en": "Nama lain 'switching regulator'?", "id": "DC-DC converter." },
  { "en": "Kelebihan 'switching regulator'?", "id": "Efisiensi daya sangat tinggi." },
  { "en": "Kelemahan 'switching regulator'?", "id": "Lebih kompleks dan ber-noise." },
  { "en": "Apa itu 'buck converter'?", "id": "Menurunkan tegangan DC (step-down)." },
  { "en": "Apa itu 'boost converter'?", "id": "Menaikkan tegangan DC (step-up)." },
  { "en": "Apa itu 'buck-boost converter'?", "id": "Bisa menaikkan atau menurunkan tegangan." },
  { "en": "Komponen utama 'switching converter'?", "id": "Saklar (MOSFET), induktor, dioda, kapasitor." },
  { "en": "Apa itu 'duty cycle' pada PWM?", "id": "Sinonim untuk duty cycle." },
  { "en": "Apa itu 'voltage supervisor'?", "id": "Sirkuit yang memonitor tegangan suplai." },
  { "en": "Fungsi 'voltage supervisor'?", "id": "Membangkitkan sinyal reset saat tegangan turun." },
  { "en": "Apa itu 'inrush current'?", "id": "Arus masuk tinggi saat power-on." },
  { "en": "Apa itu 'soft start'?", "id": "Fitur untuk membatasi 'inrush current'." },
  { "en": "Apa itu 'system basis chip' (SBC)?", "id": "IC yang mengintegrasikan transceiver dan PMIC." },
  { "en": "Singkatan SBC (System Basis Chip)?", "id": "System Basis Chip." },
  { "en": "Apa itu 'Bluetooth mesh'?", "id": "Jaringan mesh menggunakan Bluetooth Low Energy." },
  { "en": "Apa itu 'Thread'?", "id": "Protokol jaringan mesh untuk IoT." },
  { "en": "Apa itu 'Matter'?", "id": "Standar interoperabilitas untuk smart home." },
  { "en": "Apa itu 'micro-electro-mechanical system' (MEMS)?", "id": "Sistem mekanik dan elektronik miniatur." },
  { "en": "Singkatan MEMS (Micro-Electro-Mechanical Systems)?", "id": "Micro-Electro-Mechanical Systems." },
  { "en": "Contoh sensor MEMS (Micro-Electro-Mechanical Systems)?", "id": "Akselerometer, giroskop, mikrofon." },
  { "en": "Apa itu 'quality assurance' (QA)?", "id": "Proses untuk memastikan kualitas produk." },
  { "en": "Singkatan QA (Quality Assurance)?", "id": "Quality Assurance." },
  { "en": "Apa itu 'failure mode and effects analysis' (FMEA)?", "id": "Analisis mode kegagalan dan efeknya." },
  { "en": "Singkatan FMEA (Failure Mode and Effects Analysis)?", "id": "Failure Mode and Effects Analysis." },
  { "en": "Apa itu 'root cause analysis' (RCA)?", "id": "Metodologi untuk mencari akar penyebab masalah." },
  { "en": "Singkatan RCA (Root Cause Analysis)?", "id": "Root Cause Analysis." },
  { "en": "Apa itu 'pre-silicon verification'?", "id": "Verifikasi sebelum chip dibuat." },
  { "en": "Apa itu 'post-silicon validation'?", "id": "Validasi pada chip fisik yang sudah jadi." },
  { "en": "Apa itu 'bring-up'?", "id": "Proses pertama kali menyalakan hardware baru." },
  { "en": "Apa itu 'prototype'?", "id": "Versi awal dari sebuah produk." },
  { "en": "Apa itu 'production'?", "id": "Tahap produksi massal." },
  { "en": "Apa itu 'end-of-life' (EOL)?", "id": "Produk tidak lagi diproduksi atau didukung." },
  { "en": "Singkatan EOL (End-of-Life)?", "id": "End-of-Life." },
  { "en": "Apa itu 'volatile'?", "id": "Sinonim untuk memori volatile." },
  { "en": "Apa itu 'non-volatile'?", "id": "Sinonim untuk memori non-volatile." },
  { "en": "Apa itu 'GPIO (General-Purpose Input/Output)' sink?", "id": "Kemampuan pin menyerap arus." },
  { "en": "Apa itu 'GPIO (General-Purpose Input/Output)' source?", "id": "Kemampuan pin menyediakan arus." },
  { "en": "Apa itu 'datasheet'?", "id": "Dokumen spesifikasi teknis komponen." },
  { "en": "Apa itu 'errata'?", "id": "Dokumen berisi koreksi atau bug." },
  { "en": "Apa itu 'application note'?", "id": "Dokumen panduan penggunaan komponen." },
  { "en": "Apa itu 'reference design'?", "id": "Desain contoh yang sudah teruji." },
  { "en": "Apa itu 'evaluation kit' (EVK)?", "id": "Papan untuk evaluasi dan pengembangan." },
  { "en": "Singkatan EVK (Evaluation Kit)?", "id": "Evaluation Kit." },
  { "en": "Apa itu 'software development kit' (SDK)?", "id": "Kumpulan alat pengembangan software." },
  { "en": "Singkatan SDK (Software Development Kit)?", "id": "Software Development Kit." },
  { "en": "Apa itu 'application programming interface' (API)?", "id": "Antarmuka untuk interaksi antar software." },
  { "en": "Singkatan API (Application Programming Interface)?", "id": "Application Programming Interface." },
  { "en": "Apa itu 'library'?", "id": "Kumpulan kode yang bisa digunakan kembali." },
  { "en": "Apa itu 'binary'?", "id": "Sistem bilangan basis dua." },
  { "en": "Apa itu 'hexadecimal'?", "id": "Sistem bilangan basis enam belas." },
  { "en": "Apa itu 'octal'?", "id": "Sistem bilangan basis delapan." },
  { "en": "Apa itu 'bit'?", "id": "Unit data terkecil." },
  { "en": "Apa itu 'byte'?", "id": "Delapan bit." },
  { "en": "Apa itu 'nibble'?", "id": "Empat bit." },
  { "en": "Apa itu 'word'?", "id": "Ukuran data natural prosesor." },
  { "en": "Prosesor 32-bit memiliki 'word size'?", "id": "32 bit." },
  { "en": "Apa itu 'address space'?", "id": "Total memori yang bisa dialamati." },
  { "en": "Prosesor 32-bit bisa mengalamati?", "id": "4 Gigabyte (GB) memori." },
  { "en": "Apa itu 'interrupt vector table'?", "id": "Tabel alamat ISR." },
  { "en": "Apa itu 'interrupt latency'?", "id": "Waktu tunda dari interrupt hingga ISR." },
  { "en": "Apa itu 'nested interrupt'?", "id": "Interrupt yang terjadi saat ISR berjalan." },
  { "en": "Apa itu 'interrupt priority'?", "id": "Tingkat kepentingan dari sebuah interrupt." },
  { "en": "Apa itu 'nested vectored interrupt controller' (NVIC)?", "id": "Manajer interrupt canggih pada ARM Cortex-M." },
  { "en": "Singkatan NVIC (Nested Vectored Interrupt Controller)?", "id": "Nested Vectored Interrupt Controller." },
  { "en": "Apa itu 'digital filter'?", "id": "Filter yang diimplementasikan secara matematis." },
  { "en": "Apa itu 'analog filter'?", "id": "Filter yang dibuat dari komponen pasif/aktif." },
  { "en": "Apa itu 'switched-capacitor filter'?", "id": "Filter aktif yang diimplementasikan dalam IC." },
  { "en": "Apa itu 'signal conditioning'?", "id": "Memproses sinyal agar sesuai untuk tahap berikutnya." },
  { "en": "Tahapan 'signal conditioning'?", "id": "Amplifikasi, filtering, linearisasi, isolasi." },
  { "en": "Apa itu 'linearization'?", "id": "Mengubah respon non-linear menjadi linear." },
  { "en": "Metode 'linearization'?", "id": "Sirkuit analog atau look-up table (LUT)." },
  { "en": "Singkatan LUT (Look-Up Table)?", "id": "Look-Up Table." },
  { "en": "Apa itu 'isolation'?", "id": "Memisahkan sirkuit secara galvanik." },
  { "en": "Tujuan 'isolation'?", "id": "Keselamatan dan menghilangkan ground loop." },
  { "en": "Metode 'isolation'?", "id": "Optocoupler, transformator, kapasitif." },
  { "en": "Apa itu 'optocoupler'?", "id": "Isolator yang menggunakan cahaya." },
  { "en": "Apa itu 'instrumentation amplifier' (in-amp)?", "id": "Penguat diferensial presisi tinggi." },
  { "en": "Singkatan In-Amp (Instrumentation Amplifier)?", "id": "Instrumentation Amplifier." },
  { "en": "Karakteristik utama In-Amp?", "id": "CMRR sangat tinggi, gain bisa diatur." },
  { "en": "Singkatan CMRR (Common-Mode Rejection Ratio)?", "id": "Common-Mode Rejection Ratio." },
  { "en": "Apa itu 'real-time'?", "id": "Sinonim untuk 'real-time'." },
  { "en": "Apa itu 'embedded system'?", "id": "Sinonim untuk sistem tertanam." },
  { "en": "Apa itu 'microcontroller'?", "id": "Sinonim untuk mikrokontroler." },
  { "en": "Apa itu 'microprocessor'?", "id": "Sinonim untuk mikroprosesor." },
  { "en": "Apa itu 'GPIO'?", "id": "Sinonim untuk GPIO." },
  { "en": "Apa itu 'ADC'?", "id": "Sinonim untuk ADC." },
  { "en": "Apa itu 'DAC'?", "id": "Sinonim untuk DAC." },
  { "en": "Apa itu 'PWM'?", "id": "Sinonim untuk PWM." },
  { "en": "Apa itu 'UART'?", "id": "Sinonim untuk UART." },
  { "en": "Apa itu 'I2C'?", "id": "Sinonim untuk I2C." },
  { "en": "Apa itu 'SPI'?", "id": "Sinonim untuk SPI." },
  { "en": "Apa itu 'CAN bus'?", "id": "Sinonim untuk CAN bus." },
  { "en": "Apa itu 'RTOS'?", "id": "Sinonim untuk RTOS." },
  { "en": "Apa itu 'firmware'?", "id": "Sinonim untuk 'firmware'." },
  { "en": "Apa itu 'bootloader'?", "id": "Sinonim untuk 'bootloader'." },
  { "en": "Apa itu 'debugger'?", "id": "Sinonim untuk 'debugger'." },
  { "en": "Apa itu 'JTAG'?", "id": "Sinonim untuk JTAG." },
  { "en": "Apa itu 'datasheet'?", "id": "Sinonim untuk datasheet." },
  { "en": "Apa itu 'errata'?", "id": "Sinonim untuk errata." },
  { "en": "Apa itu 'application note'?", "id": "Sinonim untuk application note." },
  { "en": "Apa itu 'evaluation kit'?", "id": "Sinonim untuk 'evaluation kit'." },
  { "en": "Apa itu 'SDK'?", "id": "Sinonim untuk SDK." },
  { "en": "Apa itu 'API'?", "id": "Sinonim untuk API." },
  { "en": "Apa itu 'HAL'?", "id": "Sinonim untuk HAL." },
  { "en": "Apa itu 'BSP'?", "id": "Sinonim untuk BSP." },
  { "en": "Apa itu 'memory-mapped register'?", "id": "Register periferal yang dialamati seperti memori." },
  { "en": "Apa itu 'bit field'?", "id": "Sekelompok bit dalam sebuah register." },
  { "en": "Apa itu 'union' di C?", "id": "Struktur data untuk mengakses memori sama." },
  { "en": "Apa itu 'struct' di C?", "id": "Kumpulan variabel dalam satu nama." },
  { "en": "Apa itu 'typedef'?", "id": "Membuat nama alias untuk tipe data." },
  { "en": "Apa itu 'preprocessor directive'?", "id": "Perintah yang dieksekusi sebelum kompilasi." },
  { "en": "Contoh 'preprocessor directive'?", "id": "#include, #define, #ifdef." },
  { "en": "Apa itu 'macro'?", "id": "Potongan kode yang diberi nama." },
  { "en": "Apa itu 'header file' (.h)?", "id": "File berisi deklarasi fungsi dan variabel." },
  { "en": "Apa itu 'source file' (.c)?", "id": "File berisi definisi dan implementasi kode." },
  { "en": "Apa itu 'object file' (.o)?", "id": "Hasil kompilasi dari satu source file." },
  { "en": "Apa itu 'executable file'?", "id": "File program yang bisa dijalankan." },
  { "en": "Apa itu 'static library'?", "id": "Library yang kodenya disalin saat linking." },
  { "en": "Apa itu 'shared library' (dynamic)?", "id": "Library yang dimuat saat program berjalan." },
  { "en": "Apa itu 'compiler optimization'?", "id": "Proses optimisasi kode oleh compiler." },
  { "en": "Level optimisasi yang umum?", "id": "-O0, -O1, -O2, -O3, -Os." },
  { "en": "Level -O0 berarti?", "id": "Tidak ada optimisasi (untuk debug)." },
  { "en": "Level -Os berarti?", "id": "Optimisasi untuk ukuran kode (size)." },
  { "en": "Apa itu 'stack pointer' (SP)?", "id": "Register yang menunjuk puncak stack." },
  { "en": "Singkatan SP (Stack Pointer)?", "id": "Stack Pointer." },
  { "en": "Apa itu 'link register' (LR)?", "id": "Register penyimpan alamat kembali fungsi." },
  { "en": "Singkatan LR (Link Register)?", "id": "Link Register." },
  { "en": "Apa itu 'assembly language'?", "id": "Bahasa pemrograman level rendah." },
  { "en": "Apa itu 'machine code'?", "id": "Instruksi biner yang dimengerti CPU." },
  { "en": "Apa itu 'disassembler'?", "id": "Mengubah kode mesin ke assembly." },
  { "en": "Apa itu 'decompiler'?", "id": "Mengubah kode mesin ke bahasa tinggi." },
  { "en": "Apa itu 'pipeline' prosesor?", "id": "Teknik eksekusi instruksi tumpang tindih." },
  { "en": "Apa itu 'cache memory'?", "id": "Memori kecil dan cepat." },
  { "en": "Tujuan 'cache memory'?", "id": "Mempercepat akses ke memori utama." },
  { "en": "Apa itu 'cache hit'?", "id": "Data yang dicari ada di cache." },
  { "en": "Apa itu 'cache miss'?", "id": "Data yang dicari tidak ada di cache." },
  { "en": "Prinsip lokalitas data?", "id": "Lokalitas spasial dan temporal." },
  { "en": "Apa itu 'spatial locality'?", "id": "Kecenderungan mengakses data berdekatan." },
  { "en": "Apa itu 'temporal locality'?", "id": "Kecenderungan mengakses data sama lagi." },
  { "en": "Apa itu 'finite state machine'?", "id": "Sinonim untuk FSM." },
  { "en": "Apa itu 'state diagram'?", "id": "Diagram visual dari sebuah FSM." },
  { "en": "Apa itu 'Moore machine'?", "id": "FSM di mana output bergantung state." },
  { "en": "Apa itu 'Mealy machine'?", "id": "FSM di mana output bergantung state & input." },
  { "en": "Apa itu 'user interface' (UI)?", "id": "Antarmuka pengguna." },
  { "en": "Singkatan UI (User Interface)?", "id": "User Interface." },
  { "en": "Apa itu 'user experience' (UX)?", "id": "Pengalaman pengguna secara keseluruhan." },
  { "en": "Singkatan UX (User Experience)?", "id": "User Experience." },
  { "en": "Apa itu 'constraint' dalam sistem tertanam?", "id": "Batasan (daya, biaya, ukuran)." },
  { "en": "Contoh 'constraint'?", "id": "Konsumsi daya, biaya produksi, ukuran fisik." },
  { "en": "Apa itu 'trade-off'?", "id": "Memilih satu keuntungan dengan mengorbankan lain." },
  { "en": "Contoh 'trade-off'?", "id": "Kecepatan vs. konsumsi daya." },
  { "en": "Apa itu 'mechatronics'?", "id": "Integrasi mekanik, elektronik, dan software." },
  { "en": "Mengapa 'watchdog timer' (WDT) penting?", "id": "Untuk mereset sistem yang 'hang'." },
  { "en": "Trade-off utama RTOS vs. 'bare-metal'?", "id": "Kemudahan manajemen vs. 'overhead' minimal." },
  { "en": "Mengapa DMA (Direct Memory Access) mempercepat sistem?", "id": "Membebaskan CPU dari tugas transfer data." },
  { "en": "PWM (Pulse-Width Modulation) 8-bit memiliki resolusi?", "id": "256 level (0-255)." },
  { "en": "Berapa 'baud rate' 9600?", "id": "9600 simbol per detik." },
  { "en": "Bagaimana cara mendeteksi 'stack overflow'?", "id": "Menggunakan 'stack canary' atau MPU." },
  { "en": "Apa itu 'stack canary'?", "id": "Nilai untuk memeriksa integritas stack." },
  { "en": "Apa itu 'brown-out reset' (BOR)?", "id": "Reset akibat tegangan suplai rendah." },
  { "en": "Singkatan BOR (Brown-Out Reset)?", "id": "Brown-Out Reset." },
  { "en": "Apa itu 'memory-mapped peripheral'?", "id": "Periferal yang diakses seperti memori." },
  { "en": "Keuntungan utama arsitektur Harvard?", "id": "Akses program dan data bersamaan." },
  { "en": "Apa itu 'pipeline' pada prosesor?", "id": "Mengeksekusi instruksi secara tumpang tindih." },
  { "en": "Tujuan 'pipeline'?", "id": "Meningkatkan 'throughput' instruksi." },
  { "en": "Apa itu 'pipeline flush'?", "id": "Mengosongkan pipeline akibat salah prediksi." },
  { "en": "Apa itu 'branch prediction'?", "id": "Menebak arah percabangan dalam kode." },
  { "en": "Apa itu 'cache'?", "id": "Memori kecil dan cepat." },
  { "en": "Fungsi 'cache'?", "id": "Mempercepat akses ke memori utama." },
  { "en": "Apa itu 'interrupt vector'?", "id": "Alamat dari Interrupt Service Routine (ISR)." },
  { "en": "Apa itu 'interrupt latency'?", "id": "Waktu tunda dari event ke eksekusi ISR." },
  { "en": "Apa itu 'atomic operation'?", "id": "Operasi yang tidak bisa diinterupsi." },
  { "en": "Mengapa 'atomic operation' penting?", "id": "Melindungi data dari 'race condition'." },
  { "en": "Apa itu 'circular buffer'?", "id": "Struktur data antrian efisien." },
  { "en": "Kapan 'circular buffer' digunakan?", "id": "Saat memproses aliran data (streaming)." },
  { "en": "Apa itu 'endurance' pada memori flash?", "id": "Jumlah siklus tulis/hapus maksimum." },
  { "en": "Apa itu 'data retention'?", "id": "Kemampuan memori menyimpan data." },
  { "en": "Bagaimana 'wear leveling' bekerja?", "id": "Mendistribusikan penulisan data secara merata." },
  { "en": "Apa itu 'binary semaphore'?", "id": "Semaphore dengan dua keadaan (0 atau 1)." },
  { "en": "Fungsi 'binary semaphore'?", "id": "Untuk signaling atau mutual exclusion." },
  { "en": "Apa itu 'counting semaphore'?", "id": "Semaphore yang bisa menghitung." },
  { "en": "Apa itu 'task synchronization'?", "id": "Mengkoordinasikan eksekusi antar task." },
  { "en": "Apa itu 'preemption'?", "id": "Task prioritas tinggi menginterupsi task rendah." },
  { "en": "Apa itu 'time slicing'?", "id": "Membagi waktu CPU untuk task se-prioritas." },
  { "en": "Apa itu 'deterministic system'?", "id": "Sistem yang outputnya bisa diprediksi." },
  { "en": "Mengapa sistem 'real-time' harus deterministik?", "id": "Agar bisa memenuhi deadline secara konsisten." },
  { "en": "Apa itu 'memory fragmentation'?", "id": "Terbentuknya celah-celah memori tak terpakai." },
  { "en": "Apa itu 'garbage collection'?", "id": "Proses membebaskan memori yang tak terpakai." },
  { "en": "Apa itu 'protocol'?", "id": "Aturan untuk komunikasi data." },
  { "en": "Contoh 'protocol layer'?", "id": "Physical, data link, application." },
  { "en": "Fungsi 'physical layer'?", "id": "Mengirim bit melalui medium fisik." },
  { "en": "Fungsi 'data link layer'?", "id": "Mengelola frame dan deteksi error." },
  { "en": "CRC (Cyclic Redundancy Check) ada di layer mana?", "id": "Data link layer." },
  { "en": "Apa itu 'master/slave' architecture?", "id": "Satu perangkat (master) mengontrol lainnya." },
  { "en": "Protokol yang menggunakan 'master/slave'?", "id": "I2C dan SPI." },
  { "en": "Apa itu 'multi-master'?", "id": "Beberapa perangkat bisa menjadi master." },
  { "en": "Protokol yang mendukung 'multi-master'?", "id": "I2C dan CAN bus." },
  { "en": "Apa itu 'bus arbitration'?", "id": "Proses menentukan siapa yang berhak memakai bus." },
  { "en": "Apa itu 'logic level shifter'?", "id": "Mengkonversi antara level tegangan logika." },
  { "en": "Kapan 'logic level shifter' dibutuhkan?", "id": "Saat menghubungkan chip 3.3V dan 5V." },
  { "en": "Apa itu 'open drain' output?", "id": "Output yang hanya bisa menarik ke ground." },
  { "en": "Bus I2C (Inter-Integrated Circuit) menggunakan output jenis?", "id": "Open drain." },
  { "en": "Apa itu 'wired-AND' connection?", "id": "Menghubungkan beberapa output open-drain." },
  { "en": "Apa itu 'analog front-end' (AFE)?", "id": "Sirkuit antara sensor dan ADC." },
  { "en": "Singkatan AFE (Analog Front-End)?", "id": "Analog Front-End." },
  { "en": "Apa itu 'anti-aliasing filter'?", "id": "Filter low-pass sebelum ADC." },
  { "en": "Tujuan 'anti-aliasing filter'?", "id": "Mencegah error akibat 'aliasing'." },
  { "en": "Apa itu 'reconstruction filter'?", "id": "Filter low-pass setelah DAC." },
  { "en": "Tujuan 'reconstruction filter'?", "id": "Menghaluskan output 'staircase' dari DAC." },
  { "en": "Apa itu 'schematic'?", "id": "Diagram sirkuit elektronik." },
  { "en": "Apa itu 'layout'?", "id": "Desain fisik dari sirkuit/PCB." },
  { "en": "Apa itu 'electromagnetic compatibility' (EMC)?", "id": "Sinonim untuk EMC." },
  { "en": "Apa itu 'electromagnetic interference' (EMI)?", "id": "Sinonim untuk EMI." },
  { "en": "Sumber EMI (Electromagnetic Interference) internal?", "id": "Switching regulator, sinyal clock." },
  { "en": "Apa itu 'ground plane' pada PCB?", "id": "Lapisan tembaga besar terhubung ground." },
  { "en": "Fungsi 'ground plane'?", "id": "Menyediakan jalur kembali dan shielding." },
  { "en": "Apa itu 'form factor'?", "id": "Ukuran dan bentuk fisik perangkat." },
  { "en": "Apa itu 'bill of materials' (BOM)?", "id": "Sinonim untuk BOM." },
  { "en": "Apa itu 'end product'?", "id": "Produk akhir yang dijual ke konsumen." },
  { "en": "Apa itu 'original equipment manufacturer' (OEM)?", "id": "Perusahaan yang membuat produk untuk brand lain." },
  { "en": "Singkatan OEM (Original Equipment Manufacturer)?", "id": "Original Equipment Manufacturer." },
  { "en": "Apa itu 'proprietary'?", "id": "Teknologi tertutup milik satu perusahaan." },
  { "en": "Apa itu 'open source'?", "id": "Teknologi yang desainnya tersedia bebas." },
  { "en": "Perbedaan 'open source' hardware dan software?", "id": "Desain hardware vs. kode software." },
  { "en": "Apa itu 'sensor fusion'?", "id": "Menggabungkan data dari beberapa sensor." },
  { "en": "Tujuan 'sensor fusion'?", "id": "Mendapatkan estimasi yang lebih akurat." },
  { "en": "Algoritma umum untuk 'sensor fusion'?", "id": "Filter Kalman." },
  { "en": "Apa itu 'dead reckoning'?", "id": "Menghitung posisi dari posisi sebelumnya." },
  { "en": "Kelemahan 'dead reckoning'?", "id": "Error terakumulasi seiring waktu." },
  { "en": "Apa itu 'state' dalam FSM (Finite State Machine)?", "id": "Kondisi sistem pada satu waktu." },
  { "en": "Apa itu 'transition' dalam FSM?", "id": "Perpindahan antar state." },
  { "en": "Apa itu 'event'?", "id": "Pemicu transisi." },
  { "en": "Apa itu 'action' dalam FSM?", "id": "Aktivitas yang dilakukan saat transisi." },
  { "en": "Apa itu 'abstraction'?", "id": "Menyembunyikan detail kompleks." },
  { "en": "Contoh 'abstraction' dalam software?", "id": "HAL (Hardware Abstraction Layer)." },
  { "en": "Apa itu 'modularity'?", "id": "Memecah sistem menjadi modul independen." },
  { "en": "Keuntungan 'modularity'?", "id": "Mudah dites, dirawat, digunakan kembali." },
  { "en": "Apa itu 'code reuse'?", "id": "Menggunakan kembali kode yang sudah ada." },
  { "en": "Apa itu 'legacy code'?", "id": "Kode lama yang masih digunakan." },
  { "en": "Apa itu 'technical debt'?", "id": "Implikasi jangka panjang dari solusi pintas." },
  { "en": "Apa itu 'bit-banging'?", "id": "Mengimplementasikan protokol serial dengan software." },
  { "en": "Kelemahan 'bit-banging'?", "id": "Menggunakan banyak waktu CPU." },
  { "en": "Kapan 'bit-banging' digunakan?", "id": "Saat MCU tidak punya hardware periferal." },
  { "en": "Apa lawan dari enkripsi?", "id": "Dekripsi." },
  { "en": "Apa perbedaan 'mutex' dan 'binary semaphore'?", "id": "Mutex memiliki konsep kepemilikan (ownership)." },
  { "en": "Apa perbedaan 'stack' dan 'heap'?", "id": "Alokasi statis (otomatis) vs. dinamis (manual)." },
  { "en": "Mengapa 'volatile' keyword penting dalam interrupt?", "id": "Mencegah compiler mengoptimisasi akses variabel." },
  { "en": "Apa itu 'DMA (Direct Memory Access)' mode sirkular?", "id": "DMA yang otomatis kembali ke awal buffer." },
  { "en": "Apa itu 'dead-time generation' pada timer?", "id": "Membuat jeda non-aktif antar output PWM." },
  { "en": "Aplikasi 'dead-time generation'?", "id": "Kontrol H-bridge agar tidak korsleting." },
  { "en": "Apa itu 'quadrature encoder interface' (QEI)?", "id": "Periferal untuk membaca quadrature encoder." },
  { "en": "Singkatan QEI (Quadrature Encoder Interface)?", "id": "Quadrature Encoder Interface." },
  { "en": "Apa itu 'task notification'?", "id": "Mekanisme ITC (Inter-Task Communication) ringan di FreeRTOS." },
  { "en": "Apa itu 'software timer' pada RTOS?", "id": "Timer yang dijalankan oleh software kernel." },
  { "en": "Perbedaan 'software' dan 'hardware timer'?", "id": "Presisi dan dependensi pada CPU." },
  { "en": "Apa itu 'tickless idle' mode?", "id": "Mode hemat daya pada RTOS." },
  { "en": "Cara kerja 'tickless idle'?", "id": "Menghentikan 'tick interrupt' saat idle." },
  { "en": "Apa itu 'electromagnetic susceptibility' (EMS)?", "id": "Tingkat kerentanan perangkat terhadap EMI." },
  { "en": "Singkatan EMS (Electromagnetic Susceptibility)?", "id": "Electromagnetic Susceptibility." },
  { "en": "Apa itu 'transient voltage suppressor' (TVS) diode?", "id": "Dioda untuk proteksi lonjakan tegangan." },
  { "en": "Singkatan TVS (Transient Voltage Suppressor)?", "id": "Transient Voltage Suppressor." },
  { "en": "Apa itu 'varistor'?", "id": "Resistor yang resistansinya bergantung tegangan." },
  { "en": "Aplikasi 'varistor'?", "id": "Proteksi terhadap lonjakan tegangan." },
  { "en": "Apa itu 'gas discharge tube' (GDT)?", "id": "Komponen proteksi lonjakan daya tinggi." },
  { "en": "Singkatan GDT (Gas Discharge Tube)?", "id": "Gas Discharge Tube." },
  { "en": "Apa itu 'polyswitch' atau 'resettable fuse'?", "id": "Sekring yang bisa pulih sendiri." },
  { "en": "Prinsip kerja 'polyswitch'?", "id": "Berbasis PTC (Positive Temperature Coefficient)." },
  { "en": "Apa itu 'flyback diode'?", "id": "Dioda untuk melindungi dari lonjakan induktif." },
  { "en": "Nama lain 'flyback diode'?", "id": "Snubber diode, freewheeling diode." },
  { "en": "Di mana 'flyback diode' dipasang?", "id": "Paralel dengan beban induktif." },
  { "en": "Apa itu 'gate driver'?", "id": "Sirkuit untuk mengemudikan gerbang MOSFET/IGBT." },
  { "en": "Mengapa MOSFET (Metal-Oxide-Semiconductor Field-Effect Transistor) butuh 'gate driver'?", "id": "Untuk mengisi/mengosongkan kapasitansi gerbang cepat." },
  { "en": "Apa itu 'floating gate'?", "id": "Gerbang terisolasi pada transistor memori." },
  { "en": "Teknologi yang menggunakan 'floating gate'?", "id": "EPROM, EEPROM, dan Flash." },
  { "en": "Apa itu 'charge trap flash' (CTF)?", "id": "Teknologi memori flash alternatif." },
  { "en": "Singkatan CTF (Charge Trap Flash)?", "id": "Charge Trap Flash." },
  { "en": "Apa itu 'wear leveling'?", "id": "Teknik manajemen memori flash." },
  { "en": "Apa itu 'bad block management'?", "id": "Manajemen blok rusak di memori flash." },
  { "en": "Apa itu 'logical block addressing' (LBA)?", "id": "Metode pemetaan alamat blok." },
  { "en": "Singkatan LBA (Logical Block Addressing)?", "id": "Logical Block Addressing." },
  { "en": "Apa itu 'file system'?", "id": "Struktur untuk mengorganisir file." },
  { "en": "Contoh 'file system' untuk sistem tertanam?", "id": "FAT, LittleFS, SPIFFS." },
  { "en": "Singkatan FAT (File Allocation Table)?", "id": "File Allocation Table." },
  { "en": "Apa itu 'heap fragmentation'?", "id": "Fragmentasi pada memori heap." },
  { "en": "Apa itu 'memory pool'?", "id": "Blok memori ukuran tetap untuk alokasi." },
  { "en": "Tujuan 'memory pool'?", "id": "Menghindari fragmentasi dan alokasi cepat." },
  { "en": "Apa itu 'static allocation'?", "id": "Alokasi memori saat kompilasi." },
  { "en": "Apa itu 'dynamic allocation'?", "id": "Alokasi memori saat program berjalan." },
  { "en": "Fungsi C untuk alokasi dinamis?", "id": "malloc(), calloc(), free()." },
  { "en": "Bahaya 'dynamic allocation' di sistem 'real-time'?", "id": "Waktu eksekusi tidak deterministik." },
  { "en": "Apa itu 'object-oriented programming' (OOP)?", "id": "Paradigma pemrograman berbasis objek." },
  { "en": "Singkatan OOP (Object-Oriented Programming)?", "id": "Object-Oriented Programming." },
  { "en": "Dapatkah C++ digunakan untuk sistem tertanam?", "id": "Ya, dengan fitur-fitur tertentu." },
  { "en": "Apa itu 'template' di C++?", "id": "Membuat fungsi atau class generik." },
  { "en": "Apa itu 'RAII (Resource Acquisition Is Initialization)'?", "id": "Idiom C++ untuk manajemen sumber daya." },
  { "en": "Singkatan RAII (Resource Acquisition Is Initialization)?", "id": "Resource Acquisition Is Initialization." },
  { "en": "Apa itu 'exception handling'?", "id": "Mekanisme menangani error saat runtime." },
  { "en": "Apa itu 'endurance'?", "id": "Sinonim untuk 'endurance' memori flash." },
  { "en": "Apa itu 'retention'?", "id": "Sinonim untuk 'data retention'." },
  { "en": "Apa itu 'power-on self-test' (POST)?", "id": "Tes mandiri saat perangkat menyala." },
  { "en": "Singkatan POST (Power-On Self-Test)?", "id": "Power-On Self-Test." },
  { "en": "Apa itu 'built-in self-test' (BIST)?", "id": "Sirkuit yang bisa mengetes dirinya sendiri." },
  { "en": "Singkatan BIST (Built-In Self-Test)?", "id": "Built-In Self-Test." },
  { "en": "Apa itu 'cyclic redundancy check'?", "id": "Sinonim untuk CRC." },
  { "en": "Apa itu 'checksum'?", "id": "Sinonim untuk checksum." },
  { "en": "Perbedaan CRC dan checksum?", "id": "CRC lebih andal dalam mendeteksi error." },
  { "en": "Apa itu 'printf'?", "id": "Fungsi C standar untuk format output." },
  { "en": "Mengapa 'printf' dihindari di sistem tertanam?", "id": "Memakan banyak memori dan waktu." },
  { "en": "Alternatif 'printf'?", "id": "Logging ke UART secara manual." },
  { "en": "Apa itu 'serial plotter'?", "id": "Alat untuk memvisualisasikan data serial." },
  { "en": "IDE (Integrated Development Environment) mana yang memiliki 'serial plotter'?", "id": "Arduino IDE." },
  { "en": "Apa itu 'logic level'?", "id": "Sinonim untuk 'logic level'." },
  { "en": "Apa itu 'voltage threshold'?", "id": "Batas tegangan untuk logika 0/1." },
  { "en": "Apa itu 'hysteresis' pada input digital?", "id": "Mencegah 'bouncing' akibat sinyal lambat." },
  { "en": "Nama input dengan histeresis?", "id": "Schmitt trigger input." },
  { "en": "Apa itu 'clock skew'?", "id": "Perbedaan waktu tiba sinyal clock." },
  { "en": "Apa itu 'clock tree'?", "id": "Jaringan distribusi sinyal clock." },
  { "en": "Tujuan 'clock tree synthesis'?", "id": "Meminimalkan 'clock skew'." },
  { "en": "Apa itu 'phase-locked loop' (PLL)?", "id": "Sirkuit untuk menghasilkan sinyal clock." },
  { "en": "Singkatan PLL (Phase-Locked Loop)?", "id": "Phase-Locked Loop." },
  { "en": "Fungsi PLL (Phase-Locked Loop) pada MCU?", "id": "Mengalikan frekuensi kristal eksternal." },
  { "en": "Apa itu 'oscillator' internal?", "id": "Sumber clock internal MCU." },
  { "en": "Keuntungan 'oscillator' internal?", "id": "Mengurangi biaya komponen eksternal." },
  { "en": "Kelemahan 'oscillator' internal?", "id": "Kurang akurat dibanding kristal eksternal." },
  { "en": "Apa itu 'external interrupt'?", "id": "Interrupt yang dipicu oleh pin eksternal." },
  { "en": "Apa itu 'timer interrupt'?", "id": "Interrupt yang dipicu oleh periferal timer." },
  { "en": "Apa itu 'software interrupt'?", "id": "Interrupt yang dipicu oleh instruksi software." },
  { "en": "Apa itu 'non-maskable interrupt' (NMI)?", "id": "Interrupt prioritas tertinggi yang tak bisa diabaikan." },
  { "en": "Singkatan NMI (Non-Maskable Interrupt)?", "id": "Non-Maskable Interrupt." },
  { "en": "Apa itu 'interrupt handler'?", "id": "Sinonim untuk Interrupt Service Routine (ISR)." },
  { "en": "Apa itu 'vector table'?", "id": "Tabel yang berisi alamat handler." },
  { "en": "Apa itu 'context' dalam RTOS?", "id": "Kumpulan nilai register dari sebuah task." },
  { "en": "Penyimpanan 'context' saat 'context switch'?", "id": "Di dalam Task Control Block (TCB)." },
  { "en": "Apa itu 'yield'?", "id": "Menyerahkan sisa waktu CPU." },
  { "en": "Apa itu 'blocking' call?", "id": "Panggilan fungsi yang menunda eksekusi." },
  { "en": "Contoh 'blocking' call?", "id": "Membaca data dari sensor yang lambat." },
  { "en": "Apa itu 'non-blocking' call?", "id": "Panggilan fungsi yang langsung kembali." },
  { "en": "Apa itu 'callback hell'?", "id": "Struktur kode callback yang sangat bersarang." },
  { "en": "Solusi untuk 'callback hell'?", "id": "Menggunakan 'state machine' atau 'event queue'." },
  { "en": "Apa itu 'event queue'?", "id": "Antrian untuk menyimpan event yang masuk." },
  { "en": "Apa itu 'main loop' dalam 'event-driven'?", "id": "Loop yang memproses event dari antrian." },
  { "en": "Apa itu 'polling'?", "id": "Sinonim untuk 'polling'." },
  { "en": "Apa itu 'interrupt'?", "id": "Sinonim untuk 'interrupt'." },
  { "en": "Apa itu 'priority inversion'?", "id": "Sinonim untuk 'priority inversion'." },
  { "en": "Apa itu 'mutex'?", "id": "Sinonim untuk 'mutex'." },
  { "en": "Apa itu 'semaphore'?", "id": "Sinonim untuk 'semaphore'." },
  { "en": "Apa itu 'deadlock'?", "id": "Sinonim untuk 'deadlock'." },
  { "en": "Bagaimana cara mencegah 'deadlock'?", "id": "Mengunci mutex dengan urutan sama." },
  { "en": "Apa itu 'starvation' (dalam RTOS)?", "id": "Task tidak pernah mendapat jatah CPU." },
  { "en": "Penyebab 'starvation'?", "id": "Task prioritas tinggi terus berjalan." },
  { "en": "Apa itu 'aging' dalam penjadwalan?", "id": "Meningkatkan prioritas task yang lama menunggu." },
  { "en": "Apa itu 'task states'?", "id": "Kondisi-kondisi sebuah task (misal: running, ready)." },
  { "en": "Sebutkan beberapa 'task states'?", "id": "Ready, running, blocked, suspended." },
  { "en": "State 'ready' berarti?", "id": "Task siap jalan, menunggu jatah CPU." },
  { "en": "State 'running' berarti?", "id": "Task sedang dieksekusi oleh CPU." },
  { "en": "State 'blocked' berarti?", "id": "Task sedang menunggu event (misal: I/O)." },
  { "en": "State 'suspended' berarti?", "id": "Task dihentikan sementara secara manual." },
  { "en": "Apa itu 'idempotent operation'?", "id": "Operasi yang hasilnya sama jika diulang." },
  { "en": "Mengapa 'idempotency' penting dalam IoT?", "id": "Menangani transmisi ulang pesan." },
  { "en": "Apa itu 'Bluetooth pairing'?", "id": "Proses menghubungkan dua perangkat Bluetooth." },
  { "en": "Apa itu 'Bluetooth bonding'?", "id": "Menyimpan kunci pairing untuk koneksi otomatis." },
  { "en": "Apa itu 'Bluetooth profile'?", "id": "Spesifikasi untuk fungsi tertentu." },
  { "en": "Contoh 'Bluetooth profile'?", "id": "A2DP (Advanced Audio Distribution Profile) untuk audio." },
  { "en": "Singkatan A2DP (Advanced Audio Distribution Profile)?", "id": "Advanced Audio Distribution Profile." },
  { "en": "Apa itu 'Zigbee coordinator'?", "id": "Perangkat utama dalam jaringan Zigbee." },
  { "en": "Apa itu 'Zigbee router'?", "id": "Perangkat yang meneruskan data." },
  { "en": "Apa itu 'Zigbee end device'?", "id": "Perangkat daya rendah (misal: sensor)." },
  { "en": "Topologi jaringan Zigbee?", "id": "Star, tree, dan mesh." },
  { "en": "Apa itu 'mesh network'?", "id": "Jaringan di mana node saling terhubung." },
  { "en": "Keuntungan 'mesh network'?", "id": "Andal dan jangkauan luas." },
  { "en": "Apa itu 'single point of failure'?", "id": "Satu titik yang kegagalannya merusak sistem." },
  { "en": "Jaringan mesh tidak memiliki?", "id": "Single point of failure." },
  { "en": "Apa itu 'heap'?", "id": "Area memori untuk alokasi dinamis." },
  { "en": "Apa itu 'stack'?", "id": "Area memori untuk variabel lokal." },
  { "en": "Apa itu 'stack pointer'?", "id": "Register penunjuk puncak stack." },
  { "en": "Apa itu 'program counter'?", "id": "Register penunjuk instruksi berikutnya." },
  { "en": "Apa itu 'instruction register' (IR)?", "id": "Register penyimpan instruksi saat ini." },
  { "en": "Singkatan IR (Instruction Register)?", "id": "Instruction Register." },
  { "en": "Siklus instruksi dasar CPU?", "id": "Fetch, decode, execute." },
  { "en": "Tahap 'fetch'?", "id": "Mengambil instruksi dari memori." },
  { "en": "Tahap 'decode'?", "id": "Menerjemahkan instruksi." },
  { "en": "Tahap 'execute'?", "id": "Menjalankan instruksi." },
  { "en": "Apa itu 'Arithmetic Logic Unit' (ALU)?", "id": "Bagian CPU untuk aritmetika/logika." },
  { "en": "Singkatan ALU (Arithmetic Logic Unit)?", "id": "Arithmetic Logic Unit." },
  { "en": "Apa itu 'Control Unit' (CU)?", "id": "Bagian CPU yang mengarahkan operasi." },
  { "en": "Singkatan CU (Control Unit)?", "id": "Control Unit." },
  { "en": "Apa itu 'system bus'?", "id": "Bus yang menghubungkan komponen utama." },
  { "en": "Apa itu 'address bus'?", "id": "Bus untuk mentransfer alamat memori." },
  { "en": "Apa itu 'data bus'?", "id": "Bus untuk mentransfer data." },
  { "en": "Apa itu 'control bus'?", "id": "Bus untuk sinyal kontrol." },
  { "en": "Apa itu 'bus width'?", "id": "Jumlah jalur paralel dalam bus." },
  { "en": "Apa itu 'firmware'?", "id": "Sinonim untuk firmware." },
  { "en": "Apa itu 'bootloader'?", "id": "Sinonim untuk bootloader." },
  { "en": "Apa itu 'application software'?", "id": "Software yang menjalankan fungsi pengguna." },
  { "en": "Apa itu 'system software'?", "id": "Software yang mengelola sistem (OS, driver)." },
  { "en": "Apa itu 'middleware'?", "id": "Software di antara OS dan aplikasi." },
  { "en": "RTOS (Real-Time Operating System) adalah contoh?", "id": "System software." },
  { "en": "Apa itu 'digital signal controller' (DSC)?", "id": "Hybrid antara MCU dan DSP." },
  { "en": "Singkatan DSC (Digital Signal Controller)?", "id": "Digital Signal Controller." },
  { "en": "Apa itu 'field-programmable gate array' (FPGA)?", "id": "IC yang logikanya bisa diprogram." },
  { "en": "Singkatan FPGA (Field-Programmable Gate Array)?", "id": "Field-Programmable Gate Array." },
  { "en": "Apa itu 'application-specific integrated circuit' (ASIC)?", "id": "IC untuk aplikasi spesifik." },
  { "en": "Singkatan ASIC (Application-Specific Integrated Circuit)?", "id": "Application-Specific Integrated Circuit." },
  { "en": "FPGA (Field-Programmable Gate Array) vs. ASIC (Application-Specific Integrated Circuit)?", "id": "Fleksibilitas vs. performa dan biaya." },
  { "en": "Apa itu 'hardware description language' (HDL)?", "id": "Bahasa untuk mendeskripsikan hardware." },
  { "en": "Singkatan HDL (Hardware Description Language)?", "id": "Hardware Description Language." },
  { "en": "Contoh HDL (Hardware Description Language)?", "id": "Verilog dan VHDL." },
  { "en": "Apa itu 'synthesis'?", "id": "Mengubah kode HDL menjadi gerbang logika." },
  { "en": "Apa itu 'simulation'?", "id": "Memverifikasi fungsionalitas desain." },
  { "en": "Apa itu 'testbench'?", "id": "Kode untuk menstimulasi dan memverifikasi desain." },
  { "en": "Apa itu 'code review'?", "id": "Proses meninjau kode oleh rekan kerja." },
  { "en": "Apa itu 'pair programming'?", "id": "Dua programmer bekerja di satu komputer." },
  { "en": "Apa itu 'agile development'?", "id": "Metodologi pengembangan software iteratif." },
  { "en": "Apa itu 'scrum'?", "id": "Kerangka kerja dalam 'agile'." },
  { "en": "Apa itu 'sprint'?", "id": "Siklus kerja singkat dalam 'scrum'." },
  { "en": "Apa itu 'waterfall model'?", "id": "Model pengembangan software sekuensial." },
  { "en": "Apa itu 'V-model'?", "id": "Ekstensi dari 'waterfall model'." },
  { "en": "Apa itu 'unit'?", "id": "Bagian terkecil dari kode (fungsi/modul)." },
  { "en": "Apa itu 'module'?", "id": "Kumpulan kode dengan fungsionalitas terkait." },
  { "en": "Apa itu 'library'?", "id": "Kumpulan modul yang bisa digunakan kembali." },
  { "en": "Apa itu 'static library' (.a, .lib)?", "id": "Library yang digabungkan saat kompilasi." },
  { "en": "Apa itu 'dynamic library' (.so, .dll)?", "id": "Library yang dimuat saat runtime." },
  { "en": "Apa itu 'runtime'?", "id": "Waktu saat program sedang berjalan." },
  { "en": "Apa itu 'compile time'?", "id": "Waktu saat program sedang dikompilasi." },
  { "en": "Apa itu 'linker script'?", "id": "File yang mengontrol proses linking." },
  { "en": "Fungsi 'linker script'?", "id": "Menentukan lokasi kode dan data di memori." },
  { "en": "Apa itu 'memory section'?", "id": "Bagian dari program (misal: .text, .data)." },
  { "en": "Section '.text' berisi?", "id": "Instruksi program (kode)." },
  { "en": "Section '.data' berisi?", "id": "Variabel global yang diinisialisasi." },
  { "en": "Section '.bss' berisi?", "id": "Variabel global yang tidak diinisialisasi." },
  { "en": "Hubungan HAL (Hardware Abstraction Layer) dan driver?", "id": "HAL menggunakan driver untuk abstraksi hardware." },
  { "en": "Apa perbedaan 'bootloader' dan 'firmware'?", "id": "Bootloader memuat firmware utama." },
  { "en": "Perbedaan 'interrupt' dan 'polling'?", "id": "Reaktif (event-driven) vs. proaktif (cyclical)." },
  { "en": "Apa itu 'register bank'?", "id": "Sekelompok register di dalam CPU." },
  { "en": "Apa itu 'general purpose register'?", "id": "Register untuk penggunaan umum oleh programmer." },
  { "en": "Apa itu 'special function register' (SFR)?", "id": "Register untuk mengontrol periferal." },
  { "en": "Singkatan SFR (Special Function Register)?", "id": "Special Function Register." },
  { "en": "Apa itu 'bit-banding'?", "id": "Memetakan satu bit ke satu alamat word." },
  { "en": "Keuntungan 'bit-banding'?", "id": "Operasi bit tunggal menjadi atomik." },
  { "en": "Siapa pencipta bahasa C?", "id": "Dennis Ritchie." },
  { "en": "Di mana arsitektur ARM dikembangkan?", "id": "Acorn Computers, Cambridge, Inggris." },
  { "en": "Apa itu 'instruction set simulator' (ISS)?", "id": "Simulator yang mengeksekusi kode target." },
  { "en": "Singkatan ISS (Instruction Set Simulator)?", "id": "Instruction Set Simulator." },
  { "en": "Apa itu 'JTAG (Joint Test Action Group)' daisy chain?", "id": "Menghubungkan beberapa perangkat JTAG seri." },
  { "en": "Apa itu 'CAN (Controller Area Network)' transceiver?", "id": "IC untuk antarmuka fisik bus CAN." },
  { "en": "Apa itu 'LIN (Local Interconnect Network)' transceiver?", "id": "IC untuk antarmuka fisik bus LIN." },
  { "en": "Apa itu 'PHY (Physical Layer)' chip?", "id": "IC untuk implementasi lapisan fisik." },
  { "en": "Singkatan PHY (Physical Layer)?", "id": "Physical Layer." },
  { "en": "Contoh 'PHY (Physical Layer)' chip?", "id": "Ethernet PHY, USB PHY." },
  { "en": "Apa itu 'media access control' (MAC) address?", "id": "Alamat hardware unik." },
  { "en": "Singkatan MAC (Media Access Control)?", "id": "Media Access Control." },
  { "en": "Panjang MAC (Media Access Control) address?", "id": "48 bit." },
  { "en": "Apa itu 'watchdog kick/feed'?", "id": "Mereset timer watchdog secara periodik." },
  { "en": "Apa itu 'task scheduler'?", "id": "Sinonim untuk scheduler RTOS." },
  { "en": "Apa itu 'interrupt controller'?", "id": "Periferal yang mengelola interrupt." },
  { "en": "Apa itu 'interrupt masking'?", "id": "Menonaktifkan interrupt tertentu untuk sementara." },
  { "en": "Apa itu 'interrupt flag'?", "id": "Bit register yang menandakan interrupt." },
  { "en": "Apa itu 'interrupt vector'?", "id": "Alamat dari ISR." },
  { "en": "Apa itu 'stack frame'?", "id": "Bagian stack untuk satu panggilan fungsi." },
  { "en": "Apa itu 'function prologue'?", "id": "Kode di awal fungsi (setup stack)." },
  { "en": "Apa itu 'function epilogue'?", "id": "Kode di akhir fungsi (restore stack)." },
  { "en": "Apa itu 'recursion'?", "id": "Fungsi yang memanggil dirinya sendiri." },
  { "en": "Bahaya 'recursion' di sistem tertanam?", "id": "Risiko 'stack overflow' yang tinggi." },
  { "en": "Apa itu 'look-up table' (LUT)?", "id": "Tabel untuk pencarian data cepat." },
  { "en": "Singkatan LUT (Look-Up Table)?", "id": "Look-Up Table." },
  { "en": "Aplikasi LUT (Look-Up Table)?", "id": "Koreksi sensor, fungsi matematis." },
  { "en": "Apa itu 'fixed-point arithmetic'?", "id": "Aritmetika menggunakan representasi integer." },
  { "en": "Apa itu 'floating-point arithmetic'?", "id": "Aritmetika menggunakan representasi real." },
  { "en": "Apa itu 'software floating-point'?", "id": "Emulasi floating-point dengan software." },
  { "en": "Apa itu 'hardware floating-point unit' (FPU)?", "id": "Hardware khusus untuk operasi floating-point." },
  { "en": "Singkatan FPU (Floating-Point Unit)?", "id": "Floating-Point Unit." },
  { "en": "Apa itu 'digital signal processor' (DSP)?", "id": "Sinonim untuk DSP." },
  { "en": "Instruksi khusus pada DSP (Digital Signal Processor)?", "id": "Instruksi SIMD dan MAC." },
  { "en": "Singkatan SIMD (Single Instruction, Multiple Data)?", "id": "Single Instruction, Multiple Data." },
  { "en": "Apa itu 'finite state machine'?", "id": "Sinonim untuk FSM." },
  { "en": "Apa itu 'state transition diagram'?", "id": "Sinonim untuk state diagram." },
  { "en": "Apa itu 'event-driven programming'?", "id": "Paradigma pemrograman berbasis event." },
  { "en": "Apa itu 'superloop'?", "id": "Sinonim untuk arsitektur superloop." },
  { "en": "Apa itu 'cooperative multitasking'?", "id": "Task menyerahkan kontrol secara manual." },
  { "en": "Apa itu 'preemptive multitasking'?", "id": "OS mengontrol perpindahan antar task." },
  { "en": "RTOS (Real-Time Operating System) umumnya menggunakan?", "id": "Preemptive multitasking." },
  { "en": "Apa itu 'thread-safe'?", "id": "Kode aman digunakan oleh beberapa thread." },
  { "en": "Apa itu 'dead code'?", "id": "Kode yang tidak pernah dieksekusi." },
  { "en": "Apa itu 'code optimization'?", "id": "Sinonim untuk optimisasi kode." },
  { "en": "Apa itu 'logic bomb'?", "id": "Kode berbahaya yang aktif pada kondisi tertentu." },
  { "en": "Apa itu 'backdoor'?", "id": "Metode akses rahasia ke sistem." },
  { "en": "Apa itu 'trusted platform module' (TPM)?", "id": "Hardware untuk menyimpan kunci kriptografis." },
  { "en": "Singkatan TPM (Trusted Platform Module)?", "id": "Trusted Platform Module." },
  { "en": "Apa itu 'hardware security module' (HSM)?", "id": "Perangkat keras untuk manajemen kunci." },
  { "en": "Singkatan HSM (Hardware Security Module)?", "id": "Hardware Security Module." },
  { "en": "Apa itu 'public key infrastructure' (PKI)?", "id": "Infrastruktur untuk mengelola kunci publik." },
  { "en": "Singkatan PKI (Public Key Infrastructure)?", "id": "Public Key Infrastructure." },
  { "en": "Apa itu 'certificate authority' (CA)?", "id": "Entitas yang mengeluarkan sertifikat digital." },
  { "en": "Singkatan CA (Certificate Authority)?", "id": "Certificate Authority." },
  { "en": "Apa itu 'digital signature'?", "id": "Tanda tangan digital untuk otentikasi." },
  { "en": "Apa itu 'message authentication code' (MAC)?", "id": "Kode untuk otentikasi dan integritas pesan." },
  { "en": "Singkatan MAC (Message Authentication Code)?", "id": "Message Authentication Code." },
  { "en": "Apa itu 'man-in-the-middle' (MITM) attack?", "id": "Serangan penyadapan di tengah komunikasi." },
  { "en": "Singkatan MITM (Man-in-the-Middle)?", "id": "Man-in-the-Middle." },
  { "en": "Apa itu 'denial-of-service' (DoS) attack?", "id": "Serangan untuk membuat layanan tidak tersedia." },
  { "en": "Singkatan DoS (Denial-of-Service)?", "id": "Denial-of-Service." },
  { "en": "Apa itu 'reverse engineering'?", "id": "Menganalisis produk untuk memahami cara kerjanya." },
  { "en": "Apa itu 'fuzzing'?", "id": "Metode testing dengan input acak/invalid." },
  { "en": "Apa itu 'pen-testing' (penetration testing)?", "id": "Simulasi serangan untuk mencari kerentanan." },
  { "en": "Apa itu 'harness' dalam testing?", "id": "Framework untuk menjalankan tes." },
  { "en": "Apa itu 'mock object'?", "id": "Objek palsu untuk simulasi dalam tes." },
  { "en": "Apa itu 'stub'?", "id": "Implementasi sementara dari sebuah fungsi." },
  { "en": "Apa itu 'driver' dalam konteks testing?", "id": "Kode yang memanggil unit yang dites." },
  { "en": "Apa itu 'black-box testing'?", "id": "Testing tanpa mengetahui struktur internal." },
  { "en": "Apa itu 'white-box testing'?", "id": "Testing dengan mengetahui struktur internal." },
  { "en": "Apa itu 'gray-box testing'?", "id": "Kombinasi black-box dan white-box." },
  { "en": "Apa itu 'alpha testing'?", "id": "Testing internal oleh tim developer." },
  { "en": "Apa itu 'beta testing'?", "id": "Testing oleh pengguna eksternal sebelum rilis." },
  { "en": "Apa itu 'release candidate' (RC)?", "id": "Versi kandidat untuk rilis final." },
  { "en": "Singkatan RC (Release Candidate)?", "id": "Release Candidate." },
  { "en": "Apa itu 'general availability' (GA)?", "id": "Versi produk yang dirilis resmi." },
  { "en": "Singkatan GA (General Availability)?", "id": "General Availability." },
  { "en": "Apa itu 'product lifecycle'?", "id": "Siklus hidup sebuah produk." },
  { "en": "Apa itu 'obsolescence'?", "id": "Kondisi menjadi usang atau ketinggalan zaman." },
  { "en": "Apa itu 'technical specification'?", "id": "Dokumen yang merinci desain teknis." },
  { "en": "Apa itu 'block diagram'?", "id": "Diagram level tinggi dari komponen sistem." }


        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
