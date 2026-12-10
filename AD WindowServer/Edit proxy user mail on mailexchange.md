Full source script

```powershell
do {
    Clear-Host

    Write-Host "========================================" -ForegroundColor Cyan
    Write-Host "         QUAN LY PROXY EMAIL" -ForegroundColor Cyan
    Write-Host "========================================"
    Write-Host "1. Xoa Proxy Email cu"
    Write-Host "2. Tao Proxy Email moi"
    Write-Host "3. Xoa Proxy Email cu va tao moi"
    Write-Host "========================================"

    $Option = Read-Host "Nhap lua chon (1/2/3)"

    if ($Option -notin @("1", "2", "3")) {
        return
    }

    # Nhap thong tin user
    $User = Read-Host "Nhap ten user"

    # Tao thong tin tu ten user
    $Identity = "$User.vncert"
    $OldProxy = "SMTP:$User.vncert@vncert.vn"
    $NewProxy = "SMTP:$User@vncert.vn"

    # Giao dien Review
    Clear-Host

    Write-Host "========================================" -ForegroundColor Cyan
    Write-Host "           REVIEW THONG TIN" -ForegroundColor Cyan
    Write-Host "========================================"

    Write-Host "Ten user       : $User"
    Write-Host "Identity       : $Identity"

    if ($Option -eq "1" -or $Option -eq "3") {
        Write-Host "Proxy Email cu : $OldProxy"
    }

    if ($Option -eq "2" -or $Option -eq "3") {
        Write-Host "Proxy Email moi: $NewProxy"
    }

    Write-Host "========================================"
    Write-Host "CAU LENH SE THUC HIEN:" -ForegroundColor Yellow
    Write-Host ""

    if ($Option -eq "1" -or $Option -eq "3") {
        Write-Host "Set-ADUser -Identity `"$Identity`" -Remove @{proxyAddresses=`"$OldProxy`"}" -ForegroundColor Cyan
    }

    if ($Option -eq "2" -or $Option -eq "3") {
        Write-Host "Set-ADUser -Identity `"$Identity`" -Add @{proxyAddresses=`"$NewProxy`"}" -ForegroundColor Cyan
    }

    Write-Host ""
    Write-Host "========================================"
    Write-Host "1. Thuc hien lenh" -ForegroundColor Green
    Write-Host "2. Huy bo va thoat" -ForegroundColor Red
    Write-Host "========================================"

    $Confirm = Read-Host "Nhap lua chon (1/2)"

    if ($Confirm -ne "1") {
        return
    }

    # Thuc hien cau lenh va kiem tra ket qua
    Write-Host ""
    Write-Host "========================================"
    Write-Host "           KET QUA THUC HIEN" -ForegroundColor Cyan
    Write-Host "========================================"

    try {
        if ($Option -eq "1" -or $Option -eq "3") {
            Set-ADUser -Identity "$Identity" -Remove @{proxyAddresses="$OldProxy"} -ErrorAction Stop

            Write-Host "Xoa Proxy Email cu thanh cong!" -ForegroundColor Green
        }

        if ($Option -eq "2" -or $Option -eq "3") {
            Set-ADUser -Identity "$Identity" -Add @{proxyAddresses="$NewProxy"} -ErrorAction Stop

            Write-Host "Tao Proxy Email moi thanh cong!" -ForegroundColor Green
        }

        Write-Host ""
        Write-Host "Thuc hien lenh thanh cong!" -ForegroundColor Green
    }
    catch {
        Write-Host ""
        Write-Host "Thuc hien lenh KHONG thanh cong!" -ForegroundColor Red
        Write-Host "Noi dung loi: $($_.Exception.Message)" -ForegroundColor Red
    }

    # Lua chon tiep tuc hoac thoat
    Write-Host ""
    Write-Host "========================================"
    Write-Host "1. Quay ve QUAN LY PROXY EMAIL" -ForegroundColor Green
    Write-Host "2. Dung chuong trinh va thoat" -ForegroundColor Red
    Write-Host "========================================"

    $Continue = Read-Host "Nhap lua chon (1/2)"

} while ($Continue -eq "1")
```

Luồng hoạt động 

<img width="517" height="659" alt="image" src="https://github.com/user-attachments/assets/d45c914f-bfc2-4a74-9523-7646eb39916c" />
