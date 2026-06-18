<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Aplikasi Penjualan Dagangan</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: #f0f4f8;
            padding: 20px;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: flex-start;
        }

        .app-container {
            max-width: 1200px;
            width: 100%;
            background: white;
            border-radius: 24px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.1);
            padding: 30px 25px;
        }

        h1 {
            font-size: 28px;
            font-weight: 700;
            color: #1e293b;
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 25px;
            border-bottom: 3px solid #e2e8f0;
            padding-bottom: 15px;
        }

        h1 span {
            background: #3b82f6;
            color: white;
            font-size: 16px;
            padding: 2px 14px;
            border-radius: 30px;
            margin-left: 8px;
        }

        .summary-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 16px;
            margin-bottom: 30px;
        }

        .summary-card {
            background: #f8fafc;
            border-radius: 16px;
            padding: 18px 16px;
            border: 1px solid #e2e8f0;
            box-shadow: 0 2px 6px rgba(0,0,0,0.02);
            transition: 0.2s;
        }

        .summary-card:hover {
            border-color: #94a3b8;
            box-shadow: 0 4px 12px rgba(0,0,0,0.04);
        }

        .summary-card .label {
            font-size: 14px;
            font-weight: 600;
            color: #64748b;
            letter-spacing: 0.3px;
            text-transform: uppercase;
        }

        .summary-card .value {
            font-size: 28px;
            font-weight: 700;
            color: #0f172a;
            margin-top: 6px;
        }

        .summary-card .value.income { color: #16a34a; }
        .summary-card .value.expense { color: #dc2626; }
        .summary-card .value.profit { color: #2563eb; }
        .summary-card .value.stock { color: #7c3aed; }

        .flex-row {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 30px;
        }

        .form-box {
            flex: 1 1 300px;
            background: #f8fafc;
            border-radius: 16px;
            padding: 20px 18px;
            border: 1px solid #e2e8f0;
        }

        .form-box h2 {
            font-size: 18px;
            font-weight: 600;
            color: #1e293b;
            margin-bottom: 14px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .form-group {
            margin-bottom: 12px;
        }

        .form-group label {
            display: block;
            font-size: 13px;
            font-weight: 600;
            color: #334155;
            margin-bottom: 4px;
        }

        .form-group input, .form-group select {
            width: 100%;
            padding: 10px 12px;
            border: 1px solid #cbd5e1;
            border-radius: 10px;
            font-size: 14px;
            background: white;
            transition: 0.15s;
        }

        .form-group input:focus, .form-group select:focus {
            outline: none;
            border-color: #3b82f6;
            box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15);
        }

        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 30px;
            font-weight: 600;
            font-size: 14px;
            cursor: pointer;
            transition: 0.15s;
            background: #e2e8f0;
            color: #1e293b;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        .btn-primary {
            background: #3b82f6;
            color: white;
        }
        .btn-primary:hover {
            background: #2563eb;
            transform: translateY(-1px);
            box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
        }

        .btn-success {
            background: #22c55e;
            color: white;
        }
        .btn-success:hover {
            background: #16a34a;
            transform: translateY(-1px);
            box-shadow: 0 4px 12px rgba(34, 197, 94, 0.3);
        }

        .btn-danger {
            background: #ef4444;
            color: white;
        }
        .btn-danger:hover {
            background: #dc2626;
            transform: translateY(-1px);
            box-shadow: 0 4px 12px rgba(239, 68, 68, 0.3);
        }

        .btn-sm {
            padding: 4px 12px;
            font-size: 12px;
            border-radius: 20px;
        }

        .table-wrapper {
            overflow-x: auto;
            margin-top: 10px;
            border-radius: 12px;
            border: 1px solid #e2e8f0;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 14px;
        }

        th {
            background: #f1f5f9;
            text-align: left;
            padding: 12px 14px;
            font-weight: 600;
            color: #334155;
            border-bottom: 2px solid #e2e8f0;
        }

        td {
            padding: 10px 14px;
            border-bottom: 1px solid #e2e8f0;
            vertical-align: middle;
        }

        tr:hover td {
            background: #fafcff;
        }

        .badge {
            background: #e2e8f0;
            padding: 2px 12px;
            border-radius: 30px;
            font-size: 12px;
            font-weight: 600;
        }

        .badge-stock {
            background: #dbeafe;
            color: #1e40af;
        }

        .empty-msg {
            text-align: center;
            color: #94a3b8;
            padding: 30px 0;
            font-style: italic;
        }

        .action-buttons {
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
        }

        .footer-note {
            margin-top: 20px;
            font-size: 13px;
            color: #64748b;
            text-align: center;
            border-top: 1px solid #e2e8f0;
            padding-top: 18px;
        }

        @media (max-width: 640px) {
            .app-container { padding: 16px; }
            .summary-grid { grid-template-columns: 1fr 1fr; }
            .form-box { flex: 1 1 100%; }
        }
    </style>
</head>
<body>
    <div class="app-container" id="app">
        <h1>📦 Aplikasi Penjualan <span>Dagangan</span></h1>

        <!-- Ringkasan -->
        <div class="summary-grid">
            <div class="summary-card">
                <div class="label">💰 Total Pemasukan</div>
                <div class="value income" id="totalIncome">Rp 0</div>
            </div>
            <div class="summary-card">
                <div class="label">💸 Total Pengeluaran</div>
                <div class="value expense" id="totalExpense">Rp 0</div>
            </div>
            <div class="summary-card">
                <div class="label">📈 Keuntungan</div>
                <div class="value profit" id="totalProfit">Rp 0</div>
            </div>
            <div class="summary-card">
                <div class="label">📦 Total Stok</div>
                <div class="value stock" id="totalStock">0</div>
            </div>
        </div>

        <!-- Form Tambah Barang & Penjualan -->
        <div class="flex-row">
            <!-- Tambah Barang -->
            <div class="form-box">
                <h2>➕ Tambah Barang</h2>
                <div class="form-group">
                    <label>Nama Barang</label>
                    <input type="text" id="itemName" placeholder="Contoh: Kopi" />
                </div>
                <div class="form-group">
                    <label>Harga Beli (Rp)</label>
                    <input type="number" id="buyPrice" placeholder="1000" min="0" />
                </div>
                <div class="form-group">
                    <label>Harga Jual (Rp)</label>
                    <input type="number" id="sellPrice" placeholder="1500" min="0" />
                </div>
                <div class="form-group">
                    <label>Stok Awal</label>
                    <input type="number" id="initialStock" placeholder="10" min="0" />
                </div>
                <button class="btn btn-primary" id="addItemBtn">➕ Tambah Barang</button>
            </div>

            <!-- Catat Penjualan -->
            <div class="form-box">
                <h2>🛒 Catat Penjualan</h2>
                <div class="form-group">
                    <label>Pilih Barang</label>
                    <select id="sellItemSelect">
                        <option value="">-- Pilih Barang --</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>Jumlah Terjual</label>
                    <input type="number" id="sellQty" placeholder="1" min="1" />
                </div>
                <button class="btn btn-success" id="sellBtn">✅ Catat Penjualan</button>
                <button class="btn btn-danger" id="resetBtn" style="margin-left: 8px;">🔄 Reset Semua</button>
            </div>
        </div>

        <!-- Daftar Barang -->
        <h2 style="margin: 20px 0 12px 0; font-size: 18px;">📋 Daftar Barang</h2>
        <div class="table-wrapper">
            <table>
                <thead>
                    <tr>
                        <th>Nama</th>
                        <th>Harga Beli</th>
                        <th>Harga Jual</th>
                        <th>Stok</th>
                        <th>Total Modal</th>
                        <th>Aksi</th>
                    </tr>
                </thead>
                <tbody id="itemsTableBody">
                    <tr><td colspan="6" class="empty-msg">Belum ada barang. Tambahkan barang terlebih dahulu.</td></tr>
                </tbody>
            </table>
        </div>

        <div class="footer-note">
            💡 Setiap penjualan akan mengurangi stok, menambah pemasukan (harga jual × jumlah), dan menambah pengeluaran (harga beli × jumlah). Keuntungan = Pemasukan - Pengeluaran.
        </div>
    </div>

    <script>
        // ============================================================
        // STATE
        // ============================================================
        let items = []; // { id, name, buyPrice, sellPrice, stock }
        let nextId = 1;

        // Untuk menyimpan total akumulasi pemasukan & pengeluaran
        let totalIncome = 0;
        let totalExpense = 0;

        // ============================================================
        // DOM REFS
        // ============================================================
        const $ = (id) => document.getElementById(id);

        const totalIncomeEl = $('totalIncome');
        const totalExpenseEl = $('totalExpense');
        const totalProfitEl = $('totalProfit');
        const totalStockEl = $('totalStock');

        const itemName = $('itemName');
        const buyPrice = $('buyPrice');
        const sellPrice = $('sellPrice');
        const initialStock = $('initialStock');
        const addItemBtn = $('addItemBtn');

        const sellItemSelect = $('sellItemSelect');
        const sellQty = $('sellQty');
        const sellBtn = $('sellBtn');
        const resetBtn = $('resetBtn');

        const tbody = $('itemsTableBody');

        // ============================================================
        // FUNGSI RENDER
        // ============================================================
        function formatRupiah(amount) {
            return 'Rp ' + amount.toLocaleString('id-ID');
        }

        function updateSummary() {
            totalIncomeEl.textContent = formatRupiah(totalIncome);
            totalExpenseEl.textContent = formatRupiah(totalExpense);
            const profit = totalIncome - totalExpense;
            totalProfitEl.textContent = formatRupiah(profit);

            // Total stok
            const totalStock = items.reduce((sum, item) => sum + item.stock, 0);
            totalStockEl.textContent = totalStock;
        }

        function renderItems() {
            if (items.length === 0) {
                tbody.innerHTML = `<tr><td colspan="6" class="empty-msg">Belum ada barang. Tambahkan barang terlebih dahulu.</td></tr>`;
                return;
            }

            let html = '';
            items.forEach(item => {
                const totalModal = item.buyPrice * item.stock;
                html += `
                    <tr>
                        <td><strong>${item.name}</strong></td>
                        <td>${formatRupiah(item.buyPrice)}</td>
                        <td>${formatRupiah(item.sellPrice)}</td>
                        <td><span class="badge badge-stock">${item.stock}</span></td>
                        <td>${formatRupiah(totalModal)}</td>
                        <td>
                            <div class="action-buttons">
                                <button class="btn btn-danger btn-sm" onclick="deleteItem(${item.id})">🗑️ Hapus</button>
                            </div>
                        </td>
                    </tr>
                `;
            });
            tbody.innerHTML = html;
        }

        function populateSelect() {
            sellItemSelect.innerHTML = '<option value="">-- Pilih Barang --</option>';
            items.forEach(item => {
                const opt = document.createElement('option');
                opt.value = item.id;
                opt.textContent = `${item.name} (Stok: ${item.stock})`;
                sellItemSelect.appendChild(opt);
            });
        }

        function refreshUI() {
            updateSummary();
            renderItems();
            populateSelect();
        }

        // ============================================================
        // FUNGSI MANAJEMEN DATA
        // ============================================================
        function addItem(name, buy, sell, stock) {
            if (!name.trim()) { alert('Nama barang harus diisi.'); return false; }
            if (buy < 0 || sell < 0 || stock < 0) { alert('Nilai tidak boleh negatif.'); return false; }
            if (buy > sell) { alert('Harga beli tidak boleh lebih besar dari harga jual.'); return false; }

            const newItem = {
                id: nextId++,
                name: name.trim(),
                buyPrice: buy,
                sellPrice: sell,
                stock: stock
            };
            items.push(newItem);
            refreshUI();
            return true;
        }

        function deleteItem(id) {
            if (!confirm('Yakin ingin menghapus barang ini?')) return;
            const idx = items.findIndex(item => item.id === id);
            if (idx === -1) return;
            // Hapus item
            items.splice(idx, 1);
            refreshUI();
        }

        function sellItem(itemId, qty) {
            if (qty <= 0) { alert('Jumlah penjualan harus lebih dari 0.'); return false; }
            const item = items.find(i => i.id === itemId);
            if (!item) { alert('Barang tidak ditemukan.'); return false; }
            if (item.stock < qty) {
                alert(`Stok tidak mencukupi! Tersisa ${item.stock} ${item.name}.`);
                return false;
            }

            // Kurangi stok
            item.stock -= qty;

            // Tambahkan pemasukan: harga jual * qty
            const income = item.sellPrice * qty;
            totalIncome += income;

            // Tambahkan pengeluaran: harga beli * qty
            const expense = item.buyPrice * qty;
            totalExpense += expense;

            refreshUI();
            return true;
        }

        function resetAll() {
            if (!confirm('Reset semua data? Semua barang dan transaksi akan dihapus.')) return;
            items = [];
            totalIncome = 0;
            totalExpense = 0;
            nextId = 1;
            refreshUI();
            // Kosongkan form
            itemName.value = '';
            buyPrice.value = '';
            sellPrice.value = '';
            initialStock.value = '';
            sellQty.value = '';
        }

        // ============================================================
        // EVENT LISTENERS
        // ============================================================
        addItemBtn.addEventListener('click', () => {
            const name = itemName.value.trim();
            const buy = parseInt(buyPrice.value) || 0;
            const sell = parseInt(sellPrice.value) || 0;
            const stock = parseInt(initialStock.value) || 0;
            const success = addItem(name, buy, sell, stock);
            if (success) {
                // Kosongkan form tambah
                itemName.value = '';
                buyPrice.value = '';
                sellPrice.value = '';
                initialStock.value = '';
            }
        });

        sellBtn.addEventListener('click', () => {
            const id = parseInt(sellItemSelect.value);
            const qty = parseInt(sellQty.value) || 0;
            if (!id) { alert('Pilih barang terlebih dahulu.'); return; }
            const success = sellItem(id, qty);
            if (success) {
                sellQty.value = '';
                // refresh otomatis
            }
        });

        resetBtn.addEventListener('click', resetAll);

        // Enter key shortcuts
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') {
                if (document.activeElement === itemName || document.activeElement === buyPrice ||
                    document.activeElement === sellPrice || document.activeElement === initialStock) {
                    addItemBtn.click();
                } else if (document.activeElement === sellQty) {
                    sellBtn.click();
                }
            }
        });

        // ============================================================
        // INIT
        // ============================================================
        // Tambahkan beberapa contoh data awal agar tidak kosong
        function initSampleData() {
            const sample = [
                { name: 'Kopi', buy: 8000, sell: 12000, stock: 20 },
                { name: 'Teh', buy: 5000, sell: 8000, stock: 15 },
                { name: 'Susu', buy: 12000, sell: 18000, stock: 10 },
                { name: 'Roti', buy: 6000, sell: 10000, stock: 8 },
            ];
            sample.forEach(s => {
                addItem(s.name, s.buy, s.sell, s.stock);
            });
        }

        // Jalankan inisialisasi dengan data contoh
        initSampleData();

        // Tambahkan event untuk tombol hapus (sudah pakai onclick di HTML)
        // Fungsi deleteItem sudah dideklarasikan global

        console.log('Aplikasi Penjualan siap digunakan!');
    </script>
</body>
</html>
