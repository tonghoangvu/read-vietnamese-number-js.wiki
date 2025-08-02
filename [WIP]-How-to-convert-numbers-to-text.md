This text explains how the library works internally to convert numbers to text. I'll also cover some edge cases and decisions made during the development process.

## Background

**Disclaimer:** 

**Note:** The library make personal decisions at some edge cases, this is because there's no official sources about how to read these cases in Vietnamese. So, as a Vietnamese person, I chose the most familiar way to me. Pls report if you have any concerns.

https://vi.wikipedia.org/wiki/H%E1%BB%87_%C4%91%E1%BA%BFm_ti%E1%BA%BFng_Vi%E1%BB%87t

https://vungoi.vn/lop-5/chi-tiet-ly-thuyet-hang-cua-so-thap-phan-doc-viet-so-thap-phan-5b7e645e70d10c855f4ecbf5.html

https://www.facebook.com/watch/?v=836117030255128

https://viblo.asia/p/bai-toan-doc-so-thanh-chu-phan-1-phan-tich-de-va-nhung-manh-ghep-dau-tien-6J3Zg0OBlmB

https://viblo.asia/p/bai-toan-doc-so-thanh-chu-phan-2-hoan-chinh-chuong-trinh-duoi-100-dong-code-E375z6wd5GW

## Read small numbers < 100 and edge cases



## Read the integral part

- General rules
- Grouping rules for very large numbers: skipping empty period, flattening "ti" level

## Read the fractional part

- Case 1 digits
- Case 2 digits
- Case 3 digits
- A lot of digits

## Other technical decisions

The library uses an array of words instead of string internally, in order to support customizing the separator. So that, you can easily build the output like this (a new line character as separator).

```
một
trăm
nghìn
đơn
vị
```

The library must be able to handle these customization items:

- separator (1 space, \n,...)
- nghìn/ngàn
- chấm/phẩy
- linh/lẻ
- lăm/nhăm
- đơn vị/đồng
- tỉ/tỷ
- âm/trừ
- mười tư/mười bốn???
- **không trăm nghìn** không trăm lẻ một
- ba cham muoi bon don vi (số không dấu)