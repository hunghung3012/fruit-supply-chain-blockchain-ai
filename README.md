# 🍎 Fruit Supply Chain Management using Blockchain & AI

[![Solidity](https://img.shields.io/badge/Solidity-%23363636.svg?style=for-the-badge&logo=solidity&logoColor=white)](https://soliditylang.org/)
[![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=for-the-badge&logo=Ethereum&logoColor=white)](https://ethereum.org/)
[![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)](https://reactjs.org/)
[![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=google%20gemini&logoColor=white)](https://deepmind.google/technologies/gemini/)

Dự án này là một giải pháp toàn diện kết hợp công nghệ **Blockchain** và **Trí tuệ nhân tạo (AI)** để quản lý chuỗi cung ứng trái cây. Hệ thống đảm bảo tính minh bạch, bất biến của dữ liệu và hỗ trợ người dùng nhận diện chất lượng sản phẩm một cách thông minh.

---

## 🌟 Chức năng chính

- ⛓️ **Blockchain Traceability:** Truy xuất nguồn gốc trái cây từ lúc thu hoạch đến khi tới tay người tiêu dùng.
- 🤖 **AI Quality Inspection:** Sử dụng Computer Vision (Roboflow) để nhận diện trạng thái chín và Google Gemini để đưa ra lời khuyên bảo quản.
- 📜 **Smart Contracts:** Tự động hóa các giao dịch và quản lý hợp đồng ba bên giữa Nông dân, Trung tâm phân phối và Nhà quản lý.
- 📊 **Real-time Monitoring:** Theo dõi tình trạng vùng trồng, sản lượng và thông tin thị trường theo thời gian thực.
- 🔐 **Secure Authentication:** Hệ thống phân quyền chặt chẽ (Producer, ThirdParty, DeliveryHub, Customer, Admin, Government).

---

## 🔄 Quy trình Chuỗi Cung Ứng

```mermaid
graph TD
    A[Thu hoạch - Farmer] -->|Bán hàng| B[Bên thứ 3 - Third Party]
    B -->|Vận chuyển| C[Trung tâm phân phối - Delivery Hub]
    C -->|Đăng bán| D[Khách hàng - Customer]
    D -->|Mua hàng| E[Nhận hàng & Đánh giá]
    
    subgraph Blockchain Storage
        F[(Smart Contracts)]
    end
    
    subgraph AI Processing
        G[Roboflow: Nhận diện độ chín]
        H[Gemini: Tư vấn bảo quản]
    end
    
    A & B & C & D -.-> F
    A --> G --> H
```

---

## 🛠️ Công nghệ sử dụng

| Lớp | Công nghệ |
| :--- | :--- |
| **Blockchain** | Ethereum, Solidity, Hardhat, Ethers.js |
| **AI / Machine Learning** | Roboflow (Object Detection), Google Gemini (GenAI) |
| **Frontend** | React.js, Material UI, Web3.js |
| **Backend** | Node.js, Express.js, PostgreSQL |
| **Storage** | IPFS (via Pinata) |

---

## 🚀 Hướng dẫn Cài đặt & Chạy dự án

### 1. Yêu cầu hệ thống
- Node.js (v16+) & npm
- PostgreSQL
- MetaMask Extension
- API Keys: Roboflow, Pinata, Google Gemini

### 2. Cấu hình môi trường
Tạo file `.env` tại thư mục gốc và `fruit-supply-chain-frontend/.env`:
```env
DB_HOST=localhost
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=fruit_supply_chain
REACT_APP_ROBOFLOW_API_KEY=your_key
PINATA_API_KEY=your_key
PINATA_API_SECRET=your_secret
GOOGLE_GEMINI_API_KEY=your_key
```

### 3. Khởi động dự án
Bạn có thể sử dụng script tự động để khởi chạy toàn bộ dịch vụ:
```powershell
powershell -ExecutionPolicy Bypass -File start_project.ps1
```
Script này sẽ tự động:
1. Chạy Hardhat Node.
2. Deploy Smart Contracts.
3. Khởi chạy Backend API (Port 3000).
4. Khởi chạy Frontend React (Port 3001).

---

## 📝 Vai trò người dùng

- 👨‍🌾 **Nông dân:** Quản lý trang trại, thêm sản phẩm, thực hiện thu hoạch.
- 🚛 **Trung tâm phân phối:** Mua hàng từ nông dân, kiểm kho và bán cho khách hàng.
- 🛒 **Người tiêu dùng:** Truy xuất nguồn gốc, mua hàng và đánh giá sản phẩm.
- 🏛️ **Nhà quản lý:** Giám sát toàn bộ chuỗi cung ứng và đồng bộ hợp đồng.

---

## 📸 Hình ảnh minh họa

### ✅ Phân loại hoa quả bằng AI
Hệ thống sử dụng mô hình AI Roboflow để tự động nhận dạng loại quả và trạng thái chín (Ripe/Unripe). Sau đó, Google Gemini sẽ đưa ra lời khuyên bảo quản chi tiết.

<div align="center">
  <img src="https://github.com/user-attachments/assets/9669de90-c8d1-4370-bad7-421f63f79ee6" width="400" alt="Nhận diện Chuối">
  <img src="https://github.com/user-attachments/assets/b5891e2f-0d2c-4ccd-8b3c-b8895f945861" width="400" alt="Nhận diện Táo">
</div>

### ✅ Quản lý bằng Blockchain
Mỗi lô hoa quả sau khi phân loại sẽ được ghi nhận lên Blockchain để đảm bảo tính **minh bạch** và **bất biến**. Người dùng có thể kiểm tra lịch sử trạng thái của sản phẩm qua các Transaction Hash.

<div align="center">
  <img src="https://github.com/user-attachments/assets/817c3088-3979-4729-a5ab-33095067239c" width="800" alt="Blockchain Tracking">
</div>


---

> ✨ **Dự án là một bước tiến trong việc ứng dụng AI & Blockchain vào lĩnh vực nông nghiệp, góp phần nâng cao giá trị nông sản trên thị trường.**
