# Garmin Scrapper

Script Python đơn giản để xác thực với Garmin Connect, gọi các API endpoint và lưu phản hồi API vào `your_data/response.json`.

## Tinh nang

- Dang nhap bang token Garmin da luu (nhanh)
- Tu dong fallback sang dang nhap email/password + ho tro MFA
- Luu token de tai su dung o lan chay sau
- Wrapper goi API thong nhat, thong bao loi de hieu
- Xuat phan hoi JSON vao `your_data/response.json`

## Cau truc du an

```text
.
|-- main.py
|-- your_data/
|   `-- response.json
`-- README.md
```

## Yeu cau

- Python 3.10+
- Tai khoan Garmin Connect
- Ket noi Internet

Cai dat thu vien:

```bash
pip install garminconnect python-dotenv requests
```

## Cai dat moi truong

Tao file `.env` o thu muc goc cua du an:

```env
GARMIN_EMAIL=your_email@example.com
GARMIN_PASSWORD=your_password
# Thu muc luu token (tuy chon), mac dinh: ~/.garminconnect
GARMINTOKENS=~/.garminconnect
```

Luu y:

- Neu khong set `GARMINTOKENS`, script se dung `~/.garminconnect`.
- Lan chay dau tien, neu chua co token hop le, script se yeu cau nhap thong tin dang nhap.
- Neu tai khoan dung MFA, script se yeu cau ma OTP 1 lan.

## Cach chay

```bash
python main.py
```

Hanh vi mac dinh hien tai trong `main.py`:

- Khoi tao API client qua `init_api(...)`
- Goi `get_user_profile()`
- Thu in gia tri `vo2MaxRunning` tu du lieu profile

## Luu va tai su dung token

Script luu Garmin OAuth token bang:

```python
garmin.garth.dump(config.tokenstore)
```

Lan chay tiep theo, script se thu nap token bang:

```python
garmin = Garmin()
garmin.login(config.tokenstore)
```

Nho do ban khong can nhap lai tai khoan moi lan chay.

## File dau ra

Phan hoi API duoc ghi vao:

- `your_data/response.json`

Script ho tro ca:

- Hien thi ket qua tung API call
- Hien thi nhom nhieu API call qua `call_and_display(...)`

## Tuy chinh cho nhu cau rieng

### 1. Doi API can goi

Sua ham `run_max_metrics_logic()` trong `main.py`.

Vi du: lay du lieu buoc chan hom nay:

```python
def run_steps_logic():
    client = init_api(config.email, config.password)
    if not client:
        return

    today = datetime.date.today().strftime("%Y-%m-%d")
    call_and_display(
        client.get_steps_data,
        today,
        method_name="get_steps_data",
        api_call_desc=f"api.get_steps_data({today})",
    )

if __name__ == "__main__":
    run_steps_logic()
```

### 2. Luu du lieu theo duong dan he thong cua ban

Mac dinh:

```python
self.export_dir = Path("your_data")
```

Ban co the doi trong class `Config`, vi du:

```python
self.export_dir = Path("data/garmin")
```

### 3. Tich hop voi scheduler hoac backend rieng

Ban co the nhung script nay vao:

- Windows Task Scheduler
- Cron job
- Service Python khac
- Worker trong backend web

Mau luong de xuat:

1. Goi `init_api(...)`
2. Goi mot hoac nhieu Garmin API
3. Luu JSON dau ra vao database hoac dich vu downstream

### 4. Gom nhom nhieu endpoint trong mot lan chay

Dung grouped mode de thu thap nhieu API response trong cung mot lan chay:

```python
responses = []

ok1, profile = call_and_display(client.get_user_profile, api_call_desc="api.get_user_profile()")
responses.append(("api.get_user_profile()", profile))

ok2, steps = call_and_display(
    client.get_steps_data,
    datetime.date.today().strftime("%Y-%m-%d"),
    api_call_desc="api.get_steps_data(today)",
)
responses.append(("api.get_steps_data(today)", steps))

call_and_display(group_name="Daily Pull", api_responses=responses)
```

## Loi thuong gap

- `401 Unauthorized`: sai thong tin dang nhap hoac token het han, can dang nhap lai
- `403 Forbidden`: endpoint khong kha dung voi tai khoan/thiet bi/khu vuc cua ban
- `429 Too Many Requests`: vuot gioi han goi API, hay doi roi thu lai
- `FileNotFoundError` cho token: binh thuong o lan chay dau tien

De xoa token da luu thu cong, goi:

```python
remove_stored_tokens()
```

## Luu y bao mat

- Khong commit file `.env` chua thong tin that.
- Giu thu muc token o che do rieng tu.
- Nen dung tai khoan danh rieng cho ung dung va cap quyen toi thieu cho he thong downstream.

## Goi y cai tien (tuy chon)

- Them `requirements.txt`
- Them logging co cau truc ra file
- Them retry/backoff cho loi API tam thoi
- Tach business logic thanh cac module rieng (`auth.py`, `services.py`, `export.py`)
