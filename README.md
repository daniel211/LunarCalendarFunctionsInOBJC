# LunarCalendarFunctionsInOBJC
the source-code in Obj-C for "Computing the Vietnamese lunar calendar", converted from java source (http://www.informatik.uni-leipzig.de/~duc/amlich/)

# Vietnamese
Thư viện giúp chuyển đổi ngày tháng năm Dương lịch sang ngày tháng năm can chi Âm lịch, sử dụng thuật toán và ví dụ mẫu từ tác giả Hồ Ngọc Đức (http://www.informatik.uni-leipzig.de/~duc/amlich/)
.

## Example Usage

```objective-c
#import "VCMVietCalendar.h"

// trả về @[ngày, tháng, năm, nhuận] - nhuận = @"1" nếu là tháng nhuận
NSArray *al = [[VCMVietCalendar share] to_am:2 month:4 year:2016 TimeZone:7];
NSLog(@"%@", al); // 25, 2, 2016, 0

NSArray *nhuan = [[VCMVietCalendar share] to_am:25 month:7 year:2025 TimeZone:7];
NSLog(@"%@", nhuan); // 1, 6, 2025, 1  (mùng 1 tháng 6 nhuận)

// âm -> dương; trả về @[0, 0, 0] nếu ngày âm lịch không tồn tại
NSArray *dl = [[VCMVietCalendar share] to_duong:1 LunaMonth:6 LunaYear:2025 LunaLeap:1 TimeZone:7];
NSLog(@"%@", dl); // 25, 7, 2025
    
NSArray *ngay = [[VCMVietCalendar share] Ngay_can_chi:2 Month:4 Year:2016];
NSLog(@"ngay: %@", ngay);
NSArray *thang = [[VCMVietCalendar share] Thang_can_chi:2 Month:4 Year:2016];
NSLog(@"thang: %@", thang);
NSArray *nam = [[VCMVietCalendar share] Nam_can_chi:2 Month:4 Year:2016];
NSLog(@"nam: %@", nam);

```
