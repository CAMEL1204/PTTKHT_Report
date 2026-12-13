# CHƯƠNG 6. THIẾT KẾ HỆ THỐNG

## 6.1. Kiến trúc hệ thống (System Architecture)

### 6.1.1. Kiến trúc phân tầng (Layered Architecture – Web App PWA & FastAPI / MySQL 8.0)
Hệ thống POS Quản lý Phục vụ Bàn **Nhà hàng Bia hơi Bách Khoa** được thiết kế theo **kiến trúc 5 tầng (Layered Architecture)** theo mô hình **Web App chuẩn PWA chạy trên mạng LAN nội bộ**, sử dụng backend **Python 3.11+ (`FastAPI` + `WebSocket`)**, frontend **`HTML5 / CSS3 / Vanilla JS SPA`** và tầng lưu trữ **MySQL Server 8.0** (`InnoDB`, `utf8mb4`):

1. **Tầng Giao diện (`Presentation Layer` – `Web App PWA / Responsive SPA`):**
   - Tách thành hai cấu hình hiển thị (`Responsive Profile`) trên cùng một ứng dụng Web App duy nhất (`web_demo/static/`):
     - **POS cầm tay trên điện thoại (`Handheld PWA`, `<= 480 px`):** Mở qua trình duyệt/PWA cùng Wi-Fi LAN hoặc nút chuyển chế độ cầm tay trên PC; bố cục đơn cột, nút bấm lớn, thanh điều hướng 3 nút cạnh dưới phục vụ Nhân viên phục vụ di động gọi món, theo dõi `PHIEU_CHE_BIEN` và xác nhận `DA_PHUC_VU`.
     - **POS trên PC (`Desktop Web/App`, `1366x768+`):** Mở bằng trình duyệt hoặc cửa sổ Desktop App độc lập (`msedge --app` / `chrome --app` không thanh địa chỉ); bố cục đa cột phục vụ Quản lý (kèm khung Trợ lý AI), Lễ tân, Quầy chế biến (KDS) và Thu ngân.
   - Sử dụng **`WebSocket (/ws)`** hai chiều kết nối tới `RealtimeEventBus` để cập nhật tức thì sơ đồ bàn, tiến độ KDS và thông báo món `SAN_SANG`, kết hợp lời gọi API bất đồng bộ (`fetch()`) tới FastAPI cho mô-đun AI cuối ngày (`NFR08`) mà không chặn giao diện.
2. **Tầng API & Điều phối nghiệp vụ (`API & Application Service Layer` – `FastAPI + Services`):**
   - Cung cấp các REST API `/api/...` (xác thực Bearer Token HMAC-SHA256, kiểm soát quyền `QUAN_LY` khi cấp/khóa/đặt lại mật khẩu tài khoản) và điều phối các Use Case nghiệp vụ (`FR01–FR08`), thực thi `BR01–BR22`, áp dụng Design Patterns (State, Strategy, Observer, Factory, Facade) và điều khiển Transaction qua `IUnitOfWork` / `DBConnection`.
   - Chứa `AIAnalyticsFacade` xử lý tổng hợp báo cáo doanh thu, món đã hết và thống kê đơn quá lâu ở chế độ **chỉ đọc (`READ-ONLY`)**, kèm cơ chế Fallback SQL thuần (`SQL_FALLBACK`) khi AI ngoại tuyến.
3. **Tầng Miền dữ liệu (`Domain / Model Layer`):**
   - Chứa 23 thực thể (Pydantic schemas / `@dataclass`) ánh xạ 1-1 với 23 bảng ERD V4.2 cùng các giá trị trạng thái chuẩn hóa (`TrangThaiPhien`, `TrangThaiPhieuCheBien`, `LoaiKhuyenMai`...).
4. **Tầng Truy cập dữ liệu (`Data Access Layer`):**
   - Lớp thống nhất `DBConnection` hỗ trợ **MySQL 8.0** (`mysql-connector-python`) hoặc **SQLite** (cho chạy demo cục bộ), tách biệt hoàn toàn câu lệnh SQL khỏi giao diện và bảo toàn Transaction (`commit` / `rollback`).
5. **Tầng Cơ sở dữ liệu (`Database Layer` – `MySQL Server 8.0`):**
   - Lưu trữ tập trung 23 bảng chuẩn `InnoDB`, thực thi toàn vẹn ở mức CSDL qua `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE` (bao gồm `TenDangNhap` trên `NHAN_VIEN`), `CHECK` (MySQL 8.0.16+), `TRIGGER` và `STORED PROCEDURE`.

#### Sơ đồ 6.1.1 – Kiến trúc phân tầng tổng thể

```mermaid
flowchart TD
    subgraph PL["1. Presentation Layer (Web App PWA - HTML/CSS/JS SPA)"]
        UI_PC["POS PC / Cua so App (Quan ly, Le tan, Quay KDS, Thu ngan)"]
        UI_HH["POS Cam tay / Dien thoai Wi-Fi LAN (Nhan vien phuc vu)"]
        WS_CLI["WebSocket Client (/ws) & Fetch REST API (Bearer Token)"]
    end

    subgraph SL["2. API & Service Layer (Python FastAPI + Services + Patterns)"]
        API["FastAPI REST + WebSocket (/ws) + Auth/RBAC Guard"]
        SVC["Core Services (Auth, Table, Session, OrderKitchen, Promotion, Billing)"]
        PAT["Patterns (State, Strategy, Observer EventBus, Factory)"]
        AI_SVC["AIAnalyticsFacade (READ-ONLY + SQL_FALLBACK)"]
    end

    subgraph DL["3. Domain Layer"]
        ENT["23 Domain Entities & Pydantic Schemas / State Enums"]
    end

    subgraph DAL["4. Data Access Layer"]
        UOW["DBConnection Transaction (Commit / Rollback)"]
        REPO["SQL Queries & 3 ReadOnly AI Views"]
        POOL["DatabaseConnectionPool / Driver Wrapper"]
    end

    subgraph DB["5. Database Layer (MySQL Server 8.0 / SQLite Demo)"]
        MYSQL[("MySQL 8.0 InnoDB: 23 Bang, 30 FK, CHECK, Trigger, Stored Procedure")]
        AI_EXT["Dich vu AI (Gemini Flash REST API / SQL Fallback)"]
    end

    UI_PC --> WS_CLI
    UI_HH --> WS_CLI
    WS_CLI <--> API
    API --> SVC
    API --> AI_SVC
    SVC --> PAT
    SVC --> ENT
    SVC --> UOW
    AI_SVC --> REPO
    AI_SVC -. "HTTPS / Async" .-> AI_EXT
    UOW --> REPO
    REPO --> POOL
    POOL --> MYSQL
```

---

### 6.1.2. Kiến trúc triển khai vật lý (Deployment Diagram) và Cấu trúc mã nguồn

#### Sơ đồ 6.1.2 – Kiến trúc triển khai mạng nội bộ nhà hàng (Web App LAN + PWA)

```mermaid
flowchart LR
    subgraph CLIENT["Thiet bi Client (Trinh duyet / Cua so App --app / Dien thoai PWA)"]
        PC_QL["POS PC Quan ly (Cap TK, Giam sat, Bao cao AI)"]
        PC_LT["POS PC Le tan (Dat ban, Xep ban, Mo phien)"]
        HH_PV["Dien thoai / POS Cam tay Phuc vu (Goi mon, Giao mon, Gop/Tach)"]
        PC_KDS["POS PC Quay che bien (KDS BEP, BIA, DO_UONG)"]
        PC_TN["POS PC Thu ngan (Hoa don, Khuyen mai, Thanh toan)"]
    end

    LAN["Mang noi bo LAN / Wi-Fi Nha hang Bia hoi Bach Khoa (HTTP/WS Port 8000+)"]

    subgraph SERVER["May chu Noi bo Nha hang (FastAPI + MySQL 8.0)"]
        WEB_SRV["FastAPI App Server (REST API + WebSocket RealtimeEventBus)"]
        MYSQL_SRV[("MySQL Server 8.0 / SQLite (Database: nha_hang_bia_hoi)")]
    end

    CLOUD_AI["Dich vu AI Ngoai (Gemini Flash API - Chi goi cuoi ngay)"]

    PC_QL <--> LAN
    PC_LT <--> LAN
    HH_PV <--> LAN
    PC_KDS <--> LAN
    PC_TN <--> LAN
    LAN <--> WEB_SRV
    WEB_SRV --> MYSQL_SRV
    WEB_SRV -. "READ-ONLY HTTPS" .-> CLOUD_AI
```

#### Cấu trúc gói mã nguồn Web App (`web_demo/`)

| Thư mục / Tệp | Vai trò kỹ thuật | Thành phần tiêu biểu |
| :--- | :--- | :--- |
| `web_demo/static/` | Tầng giao diện Web App SPA & PWA (11 màn hình `UI-00..UI-10`, CSS trạng thái, chế độ 480px) | `index.html`, `styles.css`, `app.js`, `views_ops.js`, `views_admin.js`, `manifest.json`, `icon.svg` |
| `web_demo/app.py` | Tầng giao tiếp HTTP REST API, xác thực Bearer Token (`QUAN_LY` RBAC) & WebSocket `/ws` | `FastAPI`, `_require_auth`, `_require_manager`, `websocket_endpoint`, `find_free_port` |
| `web_demo/services.py` | Tầng nghiệp vụ `BR01–BR22`, Design Patterns, `RealtimeEventBus` & `AIAnalyticsFacade` | `authenticate_staff`, `create_staff`, `reset_staff_password`, `generate_eod_ai_report` |
| `web_demo/database.py` | Tầng truy cập dữ liệu, mã hóa `PBKDF2-HMAC-SHA256`, DDL 23 bảng, 3 AI Views & seed mẫu | `DBConnection`, `hash_password`, `verify_password`, `init_db`, `seed_demo_data` |
| `sql/nha_hang_bia_hoi_mysql8.sql` | Script CSDL MySQL 8.0 chuẩn triển khai sản xuất (23 bảng, 30 FK, Triggers, Stored Procs) | `CREATE TABLE`, `trg_*`, `sp_tach_phien`, `v_ai_*` |

---

## 6.2. Biểu đồ tuần tự (Sequence Diagrams)

### 6.2.1. Tiếp nhận khách đặt bàn và mở phiên phục vụ (`1:0..N`)

```mermaid
sequenceDiagram
    actor LT as Le tan (POS PC)
    participant UI as DatBanWebView (Web SPA)
    participant SVC as SessionLifecycleService
    participant UOW as UnitOfWork (MySQL)
    participant REPO as DatBan & PhanBo Repo

    LT->>UI: Tim phieu dat DA_XAC_NHAN va chon mo 1 hoac N phien (1:0..N)
    UI->>SVC: mo_phien_tu_dat_ban(ma_dat_ban, danh_sach_nhom_ban)
    activate SVC
    SVC->>UOW: begin_transaction()
    SVC->>REPO: lay_phieu_dat(ma_dat_ban)
    REPO-->>SVC: PhieuDatBan (DA_XAC_NHAN)
    SVC->>REPO: kiem_tra_chong_lan_ban(ds_ma_ban, now)
    alt Ban bi chong lan (Vi pham BR01)
        REPO-->>SVC: Co xung dot ban
        SVC->>UOW: rollback()
        SVC-->>UI: Raise BusinessConflictError("Ban dang duoc phuc vu")
        UI-->>LT: Hien thi canh bao chon ban thay the
    else Ban hop le
        loop Cho tung phien moi trong danh_sach_nhom_ban
            SVC->>REPO: tao_phien_phuc_vu(ma_dat_ban, so_khach, DANG_PHUC_VU)
            SVC->>REPO: tao_phan_bo_ban(ma_phien, ma_ban, now)
            SVC->>REPO: cap_nhat_trang_thai_ban(ma_ban, DANG_PHUC_VU)
        end
        SVC->>REPO: cap_nhat_phieu_dat(ma_dat_ban, DA_NHAN_BAN)
        SVC->>UOW: commit()
        SVC-->>UI: Danh sach MaPhien moi
        UI-->>LT: Hien thi phien da mo va cap nhat so do ban
    end
    deactivate SVC
```

### 6.2.2. Gộp nhiều phiên phục vụ vào nhóm gộp (`BR03` – `BR05`)

```mermaid
sequenceDiagram
    actor PV as Phuc vu / Le tan (POS)
    participant UI as DieuHanhPhienView (Web SPA)
    participant SVC as SessionLifecycleService
    participant UOW as UnitOfWork (MySQL)
    participant REPO as NhomGopRepo

    PV->>UI: Chon ds_ma_phien (>= 2) va chon phien_chinh
    UI->>SVC: gop_nhom_phien(ds_ma_phien, ma_phien_chinh)
    activate SVC
    alt So luong phien < 2 (Vi pham BR04)
        SVC-->>UI: Raise ValidationError("Can toi thieu 2 phien")
    else Du >= 2 phien
        SVC->>UOW: begin_transaction()
        SVC->>REPO: kiem_tra_dang_trong_nhom_khac(ds_ma_phien)
        alt Co phien thuoc nhom dang hoat dong (Vi pham BR05)
            REPO-->>SVC: Trung nhom gop
            SVC->>UOW: rollback()
            SVC-->>UI: Raise BusinessConflictError("Phien da thuoc nhom khac")
        else Hop le
            SVC->>REPO: tao_nhom_gop(now, DANG_HOAT_DONG)
            loop Moi phien trong ds_ma_phien
                SVC->>REPO: them_chi_tiet_nhom(ma_nhom_gop, ma_phien, vai_tro, now)
            end
            Note over SVC,REPO: BR03: Khong sua MaPhien tren DON_GOI_MON goc
            SVC->>UOW: commit()
            SVC-->>UI: MaNhomGop moi
            UI-->>PV: Hien thi nhom gop thanh cong
        end
    end
    deactivate SVC
```

### 6.2.3. Tách phiên phục vụ và cân bằng số khách (`BR06` – `BR07`)

```mermaid
sequenceDiagram
    actor PV as Phuc vu / Le tan (POS)
    participant UI as DieuHanhPhienView (Web SPA)
    participant SVC as SessionLifecycleService
    participant UOW as UnitOfWork (MySQL)
    participant DB as MySQL StoredProc (sp_tach_phien)

    PV->>UI: Nhap SoKhachConLai va danh sach (SoKhachTach, MaBanMoi)
    UI->>SVC: tach_phien(ma_phien_goc, so_khach_con_lai, ds_tach)
    activate SVC
    SVC->>SVC: kiem_tra_tong_khach_BR07(so_khach_truoc, so_khach_con_lai, ds_tach)
    alt Sai lech tong khach (BR07)
        SVC-->>UI: Raise ValidationError("Tong khach khong khop")
    else Tong khach hop le
        SVC->>UOW: begin_transaction()
        SVC->>DB: CALL sp_tach_phien(ma_phien_goc, so_khach_con_lai, json_ds_tach)
        alt Loi chong lan ban moi (BR01)
            DB-->>SVC: SQLSTATE Error
            SVC->>UOW: rollback()
            SVC-->>UI: Thong bao chon lai ban trong
        else Thanh cong
            Note over DB: Tao SU_KIEN_TACH_PHIEN, tao các PHIEN_PHUC_VU moi, CHI_TIET_TACH_PHIEN, PHAN_BO_BAN
            DB-->>SVC: Danh sach MaPhienMoi
            SVC->>UOW: commit()
            SVC-->>UI: Ket qua tach phien
            UI-->>PV: Cap nhat so do ban va danh sach phien moi
        end
    end
    deactivate SVC
```

### 6.2.4. Ghi nhận đơn gọi món, phân dòng `CHI_TIET_ORDER` xuống quầy và sinh `PHIEU_CHE_BIEN`

```mermaid
sequenceDiagram
    actor PV as Nhan vien phuc vu (POS cam tay/PC)
    participant UI as GoiMonWebView (Web SPA)
    participant SVC as OrderKitchenService
    participant FAC as KitchenTicketFactory
    participant UOW as UnitOfWork (MySQL)
    participant REPO as Order & Kitchen Repo

    PV->>UI: Chon cac mon, so luong, ghi chu va bam Xac nhan goi mon
    UI->>SVC: xac_nhan_don_goi_mon(ma_phien, ds_mon_dat)
    activate SVC
    SVC->>UOW: begin_transaction()
    SVC->>REPO: lay_thong_tin_mon_hien_hanh(ds_ma_mon)
    alt Co mon TAM_HET hoac NGUNG_BAN
        REPO-->>SVC: Mon khong kha dung
        SVC->>UOW: rollback()
        SVC-->>UI: Raise ItemUnavailableError(ds_mon_het)
    else Tat ca mon DANG_BAN
        SVC->>REPO: tao_don_goi_mon(ma_phien, now, DA_XAC_NHAN)
        loop Moi mon trong ds_mon_dat
            SVC->>SVC: Tinh ThanhTien = SoLuong * DonGiaNiemYet (Snapshot)
            SVC->>REPO: tao_chi_tiet_order(ma_order, snapshot, MUA, HOP_LE, now)
            SVC->>FAC: tao_phieu_che_bien(chi_tiet_order, mon.MaQuayMacDinh)
            FAC-->>SVC: PhieuCheBien(TrangThaiXuLy=DANG_CHO, ThoiGianTao=now)
            SVC->>REPO: luu_phieu_che_bien(phieu_che_bien)
        end
        SVC->>UOW: commit()
        SVC-->>UI: MaOrder va danh sach phieu da phan ve BEP / BIA / DO_UONG
        UI-->>PV: Hien thi xac nhan da gui quay
    end
    deactivate SVC
```

### 6.2.5. Quầy cập nhật `PHIEU_CHE_BIEN`, thông báo `SAN_SANG`, xác nhận `DA_PHUC_VU` và Hủy/Đổi món

```mermaid
sequenceDiagram
    actor QB as Quay che bien (POS PC KDS)
    participant KDS as QuayKDSWebView (Web SPA)
    participant SVC as OrderKitchenService
    participant OBS as RealtimeEventBus (WebSocket)
    participant REPO as Order & Kitchen Repo
    participant POS_PV as GoiMonWebView (Mobile PWA)
    actor PV as Nhan vien phuc vu

    QB->>KDS: Xem don CHI_TIET_ORDER phan theo quay (DANG_CHO)
    alt Quy trinh che bien binh thuong
        QB->>KDS: Bam Bat dau lam
        KDS->>SVC: cap_nhat_trang_thai(ma_phieu, DANG_CHE_BIEN, now)
        SVC->>REPO: update_phieu(DANG_CHE_BIEN, ThoiGianBatDauXuLy=now)
        QB->>KDS: Bam San sang
        KDS->>SVC: cap_nhat_trang_thai(ma_phieu, SAN_SANG, now)
        SVC->>REPO: update_phieu(SAN_SANG, ThoiGianHoanThanh=now)
        SVC->>REPO: tim_phan_cong_nhan_thong_bao(ma_phieu)
        SVC->>OBS: broadcast("ticket_ready", ma_phieu, ds_ma_nhan_vien)
        SVC->>REPO: cap_nhat_thoi_gian_thong_bao(ma_phieu, ThoiGianThongBao=now)
        OBS-->>POS_PV: WebSocket push "ticket_ready" (ma_phieu, ten_ban, ten_mon)
        POS_PV-->>PV: Hien thi thong bao am thanh/Popup mon SAN_SANG
        PV->>POS_PV: Giao mon va bam Da phuc vu
        POS_PV->>SVC: xac_nhan_da_phuc_vu(ma_phieu, now)
        SVC->>REPO: update_phieu(DA_PHUC_VU, ThoiGianGiaoMon=now)
    else Huy mon hoac Doi mon dong bo
        PV->>SVC: yeu_cau_huy_hoac_doi_mon(ma_chi_tiet_order, ly_do, mon_moi_opt)
        SVC->>REPO: begin_transaction()
        SVC->>REPO: cap_nhat_da_huy(ma_chi_tiet_order, ma_phieu, ly_do, now)
        opt La truong hop Doi mon (mon_moi_opt != None)
            SVC->>REPO: tao_chi_tiet_order_moi(mon_moi_opt, ThoiGianGoi=now)
            SVC->>REPO: phan_quay_va_tao_phieu_moi(DANG_CHO, ThoiGianTao=now)
        end
        SVC->>REPO: commit()
        SVC->>OBS: notify_ticket_changed(ma_quay, ma_phien)
        OBS-->>KDS: Cap nhat dong DA_HUY va hien thi phieu moi (neu doi)
    end
```

### 6.2.6. Áp dụng khuyến mãi, lập hóa đơn (gộp/tách) và 3 kịch bản thanh toán (`BR14`, `BR15`, `BR21`)

```mermaid
sequenceDiagram
    actor TN as Thu ngan (POS PC)
    participant UI as ThuNganWebView (Web SPA)
    participant PROMO as PromotionService
    participant BILL as BillingPaymentService
    participant UOW as UnitOfWork (MySQL)
    participant REPO as Billing & Promo Repo

    TN->>UI: Chon phien/nhom gop, kieu lap HD (gop hoac tach) va bam Tinh tien
    UI->>BILL: lap_hoa_don_va_ap_khuyen_mai(ds_phan_bo, ma_km_giam_opt)
    activate BILL
    BILL->>UOW: begin_transaction()
    BILL->>REPO: kiem_tra_nghia_vu_con_lai_BR14(ds_phan_bo)
    BILL->>PROMO: tinh_giam_gia_khong_tang(ds_phan_bo, ma_km_giam_opt)
    Note over PROMO: BR21: Loai tru dong TANG va phan SoLuongMuaDaSuDung
    PROMO-->>BILL: GiaTriTinhGiam, TongGiamGia, ApDungKM
    BILL->>REPO: luu_hoa_don_va_chi_tiet_hd(TongTienHang, TongGiamGia, TongPhaiThu)
    BILL->>UOW: commit()
    BILL-->>UI: MaHoaDon, TongPhaiThu
    deactivate BILL

    loop Cho den khi TienThucThuRong >= TongPhaiThu (BR15: 3 kich ban)
        TN->>UI: Nhap giao dich (TIEN_MAT / CHUYEN_KHOAN / HOAN / THAT_BAI)
        UI->>BILL: ghi_nhan_giao_dich(ma_hd, loai_gd, phuong_thuc, so_tien, trang_thai, ma_ref)
        activate BILL
        BILL->>UOW: begin_transaction()
        BILL->>REPO: chen_giao_dich_thanh_toan(now)
        BILL->>REPO: tinh_tien_thuc_thu_rong(ma_hd)
        alt Giao dich THAT_BAI hoac chua du tien
            BILL->>REPO: cap_nhat_trang_thai_hd(CHUA_THANH_TOAN / THANH_TOAN_MOT_PHAN)
        else Da du TienThucThuRong >= TongPhaiThu (hoac da xu ly HOAN can bang)
            BILL->>REPO: cap_nhat_trang_thai_hd(DA_THANH_TOAN)
            BILL->>REPO: dong_phien_va_giai_phong_ban(DA_KET_THUC, KET_THUC_PHIEN, TRONG)
        end
        BILL->>UOW: commit()
        BILL-->>UI: Cap nhat trang thai HD va lich su giao dich
        deactivate BILL
    end
```

### 6.2.7. Khai thác Trợ lý AI POS bất đồng bộ qua API (`READ-ONLY` & Fallback SQL)

```mermaid
sequenceDiagram
    actor QL as Quan ly (Web App PC)
    participant UI as ManagerAIWebView (Web SPA)
    participant API as FastAPI Async Route (/api/ai/eod-report)
    participant FAC as AIAnalyticsFacade
    participant REPO as ReadOnlyAnalyticsRepo
    participant AI as Gemini Flash API

    QL->>UI: Chon ngay, nguong SLA va bam Tao Bao cao AI cuoi ngay
    UI->>API: POST /api/ai/eod-report (fetch async, khong treo UI)
    activate API
    API->>FAC: generate_eod_ai_report(ngay, sla_phut)
    activate FAC
    FAC->>REPO: truy_van_3_view_read_only(ngay, sla_phut)
    Note over REPO: Chi SELECT tu v_ai_doanh_thu_ngay, v_ai_mon_da_het_va_huy, v_ai_don_phuc_vu_qua_lau
    REPO-->>FAC: KPIData (Doanh thu, Mon TAM_HET/DA_HUY, Phieu T_tong > SLA)
    FAC->>AI: gui_du_lieu_phan_tich_https(KPIData)
    alt Dich vu AI phan hoi hop le
        AI-->>FAC: Nhan xet tieng Viet, ban cham, khu vuc, quay, NV phuc vu
        FAC-->>API: ReportResult(nguon="AI_GEMINI", noi_dung_markdown)
    else Loi mang / Timeout / Chua cau hinh Key (NFR08)
        AI--xFAC: Timeout / ConnectionError
        FAC->>FAC: _build_sql_fallback_markdown(KPIData)
        FAC-->>API: ReportResult(nguon="SQL_FALLBACK", noi_dung_markdown)
    end
    deactivate FAC
    API-->>UI: JSON ReportResult
    deactivate API
    UI-->>QL: Hien thi KPI, bang chi tiet va bao cao Markdown
```

---

## 6.3. Biểu đồ lớp thiết kế (Design Class Diagram)

### 6.3.1. Gói `domain` – Cụm 1 (12 lớp thực thể Không gian, Đặt bàn, Phiên – Gộp – Tách, Nhân sự)

```mermaid
classDiagram
    class KHU_VUC {
        +str ma_khu_vuc
        +str ten_khu_vuc
        +Optional~str~ mo_ta
        +str trang_thai
    }
    class BAN {
        +str ma_ban
        +str ma_khu_vuc
        +str ten_ban
        +int suc_chua
        +str trang_thai
        +Optional~str~ ghi_chu
        +co_the_phuc_vu() bool
    }
    class PHIEU_DAT_BAN {
        +str ma_dat_ban
        +str ten_nguoi_dat
        +str so_dien_thoai
        +int so_luong_khach
        +datetime thoi_gian_den
        +datetime thoi_gian_ket_thuc_du_kien
        +datetime thoi_gian_tao
        +str trang_thai
        +Optional~str~ yeu_cau_dac_biet
        +Optional~str~ ghi_chu
        +kiem_tra_khoang_thoi_gian() bool
    }
    class CHI_TIET_DAT_BAN {
        +str ma_chi_tiet_dat
        +str ma_dat_ban
        +str ma_ban
        +Optional~str~ ghi_chu
    }
    class PHAN_BO_BAN {
        +str ma_phan_bo
        +str ma_phien
        +str ma_ban
        +datetime thoi_gian_bat_dau
        +Optional~datetime~ thoi_gian_ket_thuc
        +Optional~str~ ly_do_ket_thuc
        +dang_hieu_luc() bool
    }
    class PHIEN_PHUC_VU {
        +str ma_phien
        +Optional~str~ ma_dat_ban
        +datetime thoi_gian_bat_dau
        +Optional~datetime~ thoi_gian_ket_thuc
        +int so_luong_khach
        +str trang_thai
        +Optional~str~ ghi_chu
        +dang_mo() bool
    }
    class NHOM_GOP_PHIEN {
        +str ma_nhom_gop
        +datetime thoi_gian_tao
        +Optional~datetime~ thoi_gian_ket_thuc
        +str trang_thai
        +Optional~str~ ghi_chu
    }
    class CHI_TIET_NHOM_GOP {
        +str ma_chi_tiet_nhom
        +str ma_nhom_gop
        +str ma_phien
        +datetime thoi_gian_tham_gia
        +Optional~datetime~ thoi_gian_roi
        +Optional~str~ vai_tro_trong_nhom
    }
    class SU_KIEN_TACH_PHIEN {
        +str ma_su_kien
        +str ma_phien_goc
        +datetime thoi_gian_tach
        +int so_khach_truoc_tach
        +int so_khach_con_lai
        +Optional~str~ ly_do_tach
        +Optional~str~ ghi_chu
    }
    class CHI_TIET_TACH_PHIEN {
        +str ma_chi_tiet_tach
        +str ma_su_kien
        +str ma_phien_moi
        +int so_khach_tach
        +Optional~str~ ghi_chu
    }
    class NHAN_VIEN {
        +str ma_nhan_vien
        +str ho_ten
        +Optional~str~ so_dien_thoai
        +str vai_tro
        +str trang_thai
        +str ten_dang_nhap
        +str mat_khau_hash
        +dang_lam_viec() bool
    }
    class PHAN_CONG_PHUC_VU {
        +str ma_phan_cong
        +str ma_nhan_vien
        +str ma_phien
        +datetime thoi_gian_bat_dau
        +Optional~datetime~ thoi_gian_ket_thuc
        +str vai_tro_phuc_vu
        +str trang_thai
    }

    KHU_VUC "1" *-- "0..*" BAN
    PHIEU_DAT_BAN "1" *-- "1..*" CHI_TIET_DAT_BAN
    BAN "1" -- "0..*" CHI_TIET_DAT_BAN
    PHIEU_DAT_BAN "0..1" -- "0..*" PHIEN_PHUC_VU
    PHIEN_PHUC_VU "1" *-- "1..*" PHAN_BO_BAN
    BAN "1" -- "0..*" PHAN_BO_BAN
    NHOM_GOP_PHIEN "1" *-- "2..*" CHI_TIET_NHOM_GOP
    PHIEN_PHUC_VU "1" -- "0..*" CHI_TIET_NHOM_GOP
    PHIEN_PHUC_VU "1" -- "0..*" SU_KIEN_TACH_PHIEN
    SU_KIEN_TACH_PHIEN "1" *-- "1..*" CHI_TIET_TACH_PHIEN
    PHIEN_PHUC_VU "1" -- "0..1" CHI_TIET_TACH_PHIEN
    NHAN_VIEN "1" -- "0..*" PHAN_CONG_PHUC_VU
    PHIEN_PHUC_VU "1" -- "1..*" PHAN_CONG_PHUC_VU
```

### 6.3.2. Gói `domain` – Cụm 2 (11 lớp thực thể Thực đơn, Gọi món, Chế biến, Hóa đơn, Khuyến mãi)

```mermaid
classDiagram
    class DANH_MUC_MON {
        +str ma_danh_muc
        +str ten_danh_muc
        +Optional~str~ mo_ta
        +str trang_thai
    }
    class QUAY_XU_LY {
        +str ma_quay
        +str ten_quay
        +str loai_quay
        +Optional~str~ vi_tri
        +str trang_thai
    }
    class MON {
        +str ma_mon
        +str ma_danh_muc
        +str ma_quay_mac_dinh
        +str ten_mon
        +str don_vi_tinh
        +Decimal don_gia
        +str trang_thai
        +co_the_goi() bool
    }
    class DON_GOI_MON {
        +str ma_order
        +str ma_phien
        +datetime thoi_gian_tao
        +Optional~datetime~ thoi_gian_xac_nhan
        +str trang_thai
        +Optional~str~ ghi_chu
    }
    class CHI_TIET_ORDER {
        +str ma_chi_tiet_order
        +str ma_order
        +str ma_mon
        +str ten_mon_tai_thoi_diem_goi
        +str don_vi_tinh_tai_thoi_diem_goi
        +int so_luong
        +Decimal don_gia_niem_yet
        +Decimal don_gia_tinh_tien
        +Decimal thanh_tien
        +str loai_dong
        +str trang_thai_dong
        +datetime thoi_gian_goi
        +tinh_thanh_tien() Decimal
    }
    class PHIEU_CHE_BIEN {
        +str ma_phieu_che_bien
        +str ma_chi_tiet_order
        +str ma_quay
        +Optional~str~ ma_phan_cong
        +datetime thoi_gian_tao
        +Optional~datetime~ thoi_gian_bat_dau_xu_ly
        +Optional~datetime~ thoi_gian_hoan_thanh
        +Optional~datetime~ thoi_gian_thong_bao
        +Optional~datetime~ thoi_gian_giao_mon
        +str trang_thai_xu_ly
        +tinh_tong_thoi_gian_phuc_vu(now) int
        +la_qua_sla(nguong_phut) bool
    }
    class HOA_DON {
        +str ma_hoa_don
        +datetime thoi_gian_lap
        +Decimal tong_tien_hang
        +Decimal tong_giam_gia
        +Decimal tong_phai_thu
        +str trang_thai
        +tinh_tong_phai_thu() Decimal
    }
    class CHI_TIET_HOA_DON {
        +str ma_chi_tiet_hd
        +str ma_hoa_don
        +str ma_chi_tiet_order
        +str kieu_phan_bo
        +Optional~Decimal~ so_luong_phan_bo
        +Decimal so_tien_phan_bo
    }
    class GIAO_DICH_THANH_TOAN {
        +str ma_giao_dich
        +str ma_hoa_don
        +datetime thoi_gian_giao_dich
        +str loai_giao_dich
        +str phuong_thuc
        +Decimal so_tien
        +str trang_thai
        +Optional~str~ ma_tham_chieu
    }
    class KHUYEN_MAI {
        +str ma_khuyen_mai
        +str ten_khuyen_mai
        +str loai_khuyen_mai
        +datetime thoi_gian_bat_dau
        +datetime thoi_gian_ket_thuc
        +Optional~str~ ma_mon_mua
        +Optional~int~ so_luong_mua
        +Optional~str~ ma_mon_tang
        +Optional~int~ so_luong_tang
        +Optional~Decimal~ ty_le_giam
        +Optional~Decimal~ gia_tri_hoa_don_toi_thieu
        +str trang_thai
        +dang_hieu_luc(now) bool
    }
    class AP_DUNG_KHUYEN_MAI {
        +str ma_ap_dung
        +str ma_khuyen_mai
        +Optional~str~ ma_phien
        +Optional~str~ ma_hoa_don
        +Optional~str~ ma_chi_tiet_order_tang
        +Optional~int~ so_luong_mua_da_su_dung
        +Optional~int~ so_luong_tang_thuc_te
        +Decimal so_tien_giam
        +datetime thoi_gian_ap_dung
    }

    DANH_MUC_MON "1" -- "0..*" MON
    QUAY_XU_LY "1" -- "0..*" MON
    DON_GOI_MON "1" *-- "1..*" CHI_TIET_ORDER
    MON "1" -- "0..*" CHI_TIET_ORDER
    CHI_TIET_ORDER "1" -- "0..1" PHIEU_CHE_BIEN
    QUAY_XU_LY "1" -- "0..*" PHIEU_CHE_BIEN
    HOA_DON "1" *-- "1..*" CHI_TIET_HOA_DON
    CHI_TIET_ORDER "1" -- "0..*" CHI_TIET_HOA_DON
    HOA_DON "1" *-- "0..*" GIAO_DICH_THANH_TOAN
    KHUYEN_MAI "1" -- "0..*" AP_DUNG_KHUYEN_MAI
    MON "0..1" -- "0..*" KHUYEN_MAI
    HOA_DON "0..1" -- "0..*" AP_DUNG_KHUYEN_MAI
    CHI_TIET_ORDER "0..1" -- "0..1" AP_DUNG_KHUYEN_MAI
```

### 6.3.3. Gói `services`, `repositories`, `ai` và `db`

```mermaid
classDiagram
    class IUnitOfWork {
        <<interface>>
        +begin()
        +commit()
        +rollback()
    }
    class MySqlUnitOfWork {
        -DatabaseConnectionPool pool
        -connection
        +begin()
        +commit()
        +rollback()
    }
    class DatabaseConnectionPool {
        <<singleton>>
        -instance
        +get_instance() DatabaseConnectionPool
        +get_connection()
    }
    class TableAllocationService {
        -IUnitOfWork uow
        +dat_ban(dto) PHIEU_DAT_BAN
        +phan_bo_ban(ma_phien, ma_ban) PHAN_BO_BAN
    }
    class SessionLifecycleService {
        -IUnitOfWork uow
        +mo_phien_dat_ban(ma_dat_ban, nhom) list
        +gop_phien(ds_phien, phien_chinh) NHOM_GOP_PHIEN
        +tach_phien(ma_phien, con_lai, ds_tach) list
    }
    class OrderKitchenService {
        -IUnitOfWork uow
        -IKitchenNotifier notifier
        +xac_nhan_order(ma_phien, ds_mon) DON_GOI_MON
        +cap_nhat_phieu(ma_phieu, trang_thai) PHIEU_CHE_BIEN
        +huy_hoac_doi_mon(ma_ct_order, ly_do, mon_moi)
    }
    class BillingPaymentService {
        -IUnitOfWork uow
        -IPromotionEngine promo_engine
        +lap_hoa_don(ds_phan_bo, ma_km) HOA_DON
        +ghi_nhan_giao_dich(ma_hd, dto) GIAO_DICH_THANH_TOAN
    }
    class AIAnalyticsFacade {
        -ReadOnlyAnalyticsRepository repo
        -AIClient client
        -SqlFallbackAnalyzer fallback
        +tao_bao_cao_doanh_thu(tu, den, cau_hoi) ReportResult
        +thong_ke_mon_da_het(tu, den) ReportResult
        +thong_ke_don_qua_lau(sla_phut) ReportResult
    }
    class ReadOnlyAnalyticsRepository {
        +truy_van_doanh_thu(tu, den) dict
        +truy_van_mon_het_va_huy(tu, den) list
        +truy_van_phieu_tre_sla(sla_phut) list
    }

    IUnitOfWork <|.. MySqlUnitOfWork
    MySqlUnitOfWork --> DatabaseConnectionPool
    TableAllocationService --> IUnitOfWork
    SessionLifecycleService --> IUnitOfWork
    OrderKitchenService --> IUnitOfWork
    BillingPaymentService --> IUnitOfWork
    AIAnalyticsFacade --> ReadOnlyAnalyticsRepository
    ReadOnlyAnalyticsRepository --> DatabaseConnectionPool
```

### 6.3.4. Tầng giao diện Web App (`web_demo/static/` – Giao diện Responsive cho Mobile PWA & Desktop PC)

```mermaid
classDiagram
    class AppRouterSPA {
        +NHAN_VIEN current_staff
        +str auth_token
        +bool handheld_mode
        +navigateTo(screen_id)
        +connectWebSocket()
        +api(url, options)
    }
    class RealtimeEventBus {
        -set clients
        +connect(ws)
        +disconnect(ws)
        +broadcast(event, payload)
    }
    class AIAnalyticsFacade {
        +generate_eod_ai_report(ngay, sla_phut)
    }
    class HandheldWaiterViews {
        +renderUI01_TableMap()
        +renderUI03_SessionOps()
        +renderUI06_OrderAndTickets()
        +showReadyBellModal()
    }
    class KDSKitchenView {
        +renderUI07_KDS()
        +transitionTicket(action)
    }
    class CashierBillingView {
        +renderUI09_Billing()
        +createInvoice()
        +recordPayment()
    }
    class ManagerDashboardView {
        +renderUI04_StaffAccounts()
        +renderUI05_MenuStations()
        +renderUI08_Promotions()
        +renderUI10_ManagerAI()
    }

    AppRouterSPA o-- HandheldWaiterViews
    AppRouterSPA o-- KDSKitchenView
    AppRouterSPA o-- CashierBillingView
    AppRouterSPA o-- ManagerDashboardView
    AppRouterSPA <--> RealtimeEventBus : "WebSocket /ws"
    ManagerDashboardView ..> AIAnalyticsFacade : "POST /api/ai/eod-report"
```

---

## 6.4. Thiết kế Subsystem và Interface

### 6.4.1. Kiến trúc Subsystem (9 Subsystem nghiệp vụ & AI)

```mermaid
flowchart LR
    UI_SUB["PresentationSubsystem (Web App PWA: Mobile LAN & Desktop)"]

    subgraph CORE_SUB["8 Business Subsystems"]
        S1["Sub1. TableSpaceSubsystem (KHU_VUC, BAN)"]
        S2["Sub2. ReservationAllocSubsystem (PHIEU_DAT_BAN, PHAN_BO_BAN)"]
        S3["Sub3. SessionLifecycleSubsystem (PHIEN, NHOM_GOP, TACH_PHIEN)"]
        S4["Sub4. StaffAssignmentSubsystem (NHAN_VIEN, PHAN_CONG)"]
        S5["Sub5. MenuStationSubsystem (DANH_MUC_MON, MON, QUAY_XU_LY)"]
        S6["Sub6. OrderKitchenSubsystem (DON_GOI_MON, CHI_TIET_ORDER, PHIEU_CHE_BIEN)"]
        S7["Sub7. PromotionSubsystem (KHUYEN_MAI, AP_DUNG_KHUYEN_MAI)"]
        S8["Sub8. BillingPaymentSubsystem (HOA_DON, CHI_TIET_HOA_DON, GIAO_DICH)"]
    end

    S9["Sub9. AIAnalyticsSubsystem (READ-ONLY: Doanh thu, Mon het, Don qua lau)"]
    PERSIST["SharedPersistenceSubsystem (IUnitOfWork, Repositories, MySQL 8.0)"]

    UI_SUB --> S1
    UI_SUB --> S2
    UI_SUB --> S3
    UI_SUB --> S4
    UI_SUB --> S5
    UI_SUB --> S6
    UI_SUB --> S7
    UI_SUB --> S8
    UI_SUB --> S9

    S3 --> S2
    S6 --> S5
    S6 --> S4
    S8 --> S7
    S8 --> S6

    S1 --> PERSIST
    S2 --> PERSIST
    S3 --> PERSIST
    S4 --> PERSIST
    S5 --> PERSIST
    S6 --> PERSIST
    S7 --> PERSIST
    S8 --> PERSIST
    S9 -. "SELECT READ-ONLY" .-> PERSIST
```

### 6.4.2. Đặc tả chi tiết các Interface (`typing.Protocol` trong Python)

| Interface | Thuộc Subsystem | Các phương thức chính | Trách nhiệm & Ngoại lệ chính |
| :--- | :--- | :--- | :--- |
| `IUnitOfWork` | SharedPersistence | `begin()`, `commit()`, `rollback()` | Đảm bảo tính nguyên tử ACID khi thao tác đa bảng trên MySQL 8.0. |
| `ITableAllocationService` | `Sub1`, `Sub2` | `tao_va_xac_nhan_dat_ban()`, `kiem_tra_ban_kha_dung()`, `phan_bo_ban()` | Thực thi chống trùng lịch `BR02` và chống chồng lấn bàn `BR01`. |
| `ISessionLifecycleService` | `Sub3` | `mo_phien_tu_dat_ban()`, `mo_phien_vang_lai()`, `chuyen_ban()`, `gop_nhom_phien()`, `tach_phien()` | Thực thi quan hệ `1:0..N`, giữ nguyên order gốc `BR03–BR05`, cân bằng khách `BR06–BR07`. |
| `IStaffAssignmentService` | `Sub4` | `phan_cong_phuc_vu()`, `ket_thuc_phan_cong()`, `lay_nhan_vien_dang_phan_cong()` | Cung cấp danh sách nhân viên hợp lệ cho giao món (`BR10`, `BR20`). |
| `IMenuStationService` | `Sub5` | `quan_ly_mon()`, `bao_tam_het_mon()`, `lay_thuc_don_theo_quay()` | Quản lý quy cách bán theo `MaMon` và trạng thái `DANG_BAN` / `TAM_HET`. |
| `IOrderKitchenService` | `Sub6` | `xac_nhan_don_goi_mon()`, `cap_nhat_trang_thai_phieu()`, `xac_nhan_da_phuc_vu()`, `huy_hoac_doi_mon()` | Snapshot giá `CHI_TIET_ORDER`, phân quầy theo `MaQuayMacDinh`, cập nhật `PHIEU_CHE_BIEN` + 5 mốc `DATETIME`. |
| `IKitchenNotificationObserver` | `Sub6` ↔ `UI` | `on_ticket_ready()`, `on_ticket_changed()` | Giao diện Observer phát sự kiện từ Service qua `RealtimeEventBus` (`WebSocket /ws`) tới các trình duyệt POS (`BR11`). |
| `IPromotionEngine` | `Sub7` | `ap_dung_mua_tang_phien()`, `tinh_gia_tri_khong_tang()`, `ap_dung_giam_phan_tram_hoa_don()` | Thực thi `BR12`, `BR13`, `BR16`, `BR17` và quy tắc chỉ giảm `%` trên các món không tặng (`BR21`). |
| `IBillingPaymentService` | `Sub8` | `lap_hoa_don()`, `ghi_nhan_giao_dich()`, `dong_phien_sau_thanh_toan()` | Kiểm tra phân bổ `BR14` và xử lý 3 kịch bản thanh toán `BR15`. |
| `IAIAnalyticsService` | `Sub9` | `phan_tich_doanh_thu()`, `thong_ke_mon_da_het()`, `thong_ke_don_phuc_vu_qua_lau()`, `hoi_dap_so_lieu()` | Đọc `READ-ONLY` từ MySQL 8.0 (`BR22`) kèm cơ chế Fallback SQL thuần (`NFR08`). |

#### Mã khai báo Interface tiêu biểu (`src/services/interfaces.py`)

```python
from datetime import datetime
from decimal import Decimal
from typing import Optional, Protocol


class IOrderKitchenService(Protocol):
    def xac_nhan_don_goi_mon(self, ma_phien: str, ds_mon_dat: list[dict]) -> str:
        """Luu DON_GOI_MON, snapshot CHI_TIET_ORDER, phan quay va tao PHIEU_CHE_BIEN DANG_CHO."""
        ...

    def cap_nhat_trang_thai_phieu(
        self, ma_phieu: str, trang_thai_moi: str, thoi_diem: datetime
    ) -> None:
        """Quay cap nhat DANG_CHE_BIEN / SAN_SANG len PHIEU_CHE_BIEN va thong bao BR11."""
        ...

    def xac_nhan_da_phuc_vu(self, ma_phieu: str, thoi_diem: datetime) -> None:
        """Phuc vu xac nhan DA_PHUC_VU va luu ThoiGianGiaoMon."""
        ...

    def huy_hoac_doi_mon(
        self,
        ma_chi_tiet_order: str,
        ly_do: str,
        ma_mon_moi: Optional[str] = None,
        so_luong_moi: Optional[int] = None,
    ) -> Optional[str]:
        """Cap nhat DA_HUY dong bo; neu co ma_mon_moi thi tao dong + phieu moi o DANG_CHO."""
        ...


class IPromotionEngine(Protocol):
    def ap_dung_mua_tang_phien(self, ma_phien: str) -> list[str]:
        """Kiem tra so luong mua kha dung (BR13, BR17), sinh dong TANG gia 0 (BR12)."""
        ...

    def tinh_giam_phan_tram_khong_tang(
        self, ma_hoa_don: str, ds_chi_tiet_hd: list[dict], ma_khuyen_mai: Optional[str]
    ) -> Decimal:
        """BR21: Tinh GIAM_PHAN_TRAM chi tren gia tri cac mon khong tang."""
        ...


class IAIAnalyticsService(Protocol):
    def phan_tich_doanh_thu(
        self, tu_ngay: datetime, den_ngay: datetime, cau_hoi: Optional[str] = None
    ) -> dict:
        """READ-ONLY (BR22): Bao cao doanh thu AI hoac fallback SQL thuan (NFR08)."""
        ...

    def thong_ke_mon_da_het(self, tu_ngay: datetime, den_ngay: datetime) -> dict:
        """Thong ke mon TAM_HET, ty le huy do het mon va goi y mon thay the."""
        ...

    def thong_ke_don_phuc_vu_qua_lau(self, nguong_sla_phut: int) -> dict:
        """Phan tich 5 moc DATETIME tren PHIEU_CHE_BIEN de phat hien diem nghen theo quay."""
        ...
```
