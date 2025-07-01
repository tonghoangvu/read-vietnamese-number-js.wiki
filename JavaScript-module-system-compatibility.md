JavaScript có 2 module system phổ biến:

- ESM: tiêu chuẩn của JavaScript, hoạt động trong các trình duyệt và Node.js v12 trở lên
- CommonJS: mặc định của Node.js, không hoạt động trong trình duyệt

Hai module system trên có syntax nhập/xuất module khác nhau:

- ESM: sử dụng `import` và `export`
- CommonJS: sử dụng `require()`, `exports` và `module.exports`

Project đang hoạt động với module system nào thì cần sử dụng syntax tương ứng.
Ví dụ với CommonJS không thể dùng `import` mà phải dùng `require()`, và ngược lại.

### Hybrid package

Thư viện `read-vietnamese-number` là một hybrid package, hoạt động được với cả ESM và CommonJS.

```js
// ESM
import { doReadNumber, ReadingConfig } from 'read-vietnamese-number'

console.log(doReadNumber(new ReadingConfig(), '100'))
```

```js
// CommonJS
const rvn = require('read-vietnamese-number')

console.log(rvn.doReadNumber(new rvn.ReadingConfig(), '100'))
```

**Lưu ý:**
Nên dùng một syntax thống nhất để import thư viện, tránh dùng cả hai vì sẽ gây ra [dual package hazard](https://nodejs.org/api/packages.html#dual-package-hazard).

### Which import syntax should I use?

#### Browsers

Cần dùng `import` để nhập thư viện trực tiếp trong trình duyệt (môi trường ESM).

```html
<script type="module">
  import {} from 'https://unpkg.com/read-vietnamese-number'
  // ...
</script>
```

#### JavaScript bundlers

Các JavaScript bundler như Vite hay Webpack sử dụng `import` để nhập các module theo mặc định.
Nên dùng `import` trong trường hợp này, tránh lỗi không tương thích và cấu hình phức tạp.

```js
import {} from 'read-vietnamese-number'
```

**Chú ý:**
Các bundler xử lý `import` không tương đương với ESM tiêu chuẩn.
Các bundler cho phép `import` nhập được TypeScript và cả những asset khác như JSON hay CSS (tham khảo hỗ trợ trên homepage của bundler).

#### Node.js

Các project chạy trên môi trường Node.js sử dụng được cả ESM và CommonJS.

```js
// ESM (Node.js v12+)
import {} from 'read-vietnamese-number'
```

```js
// CommonJS
const rvn = require('read-vietnamese-number')
```

Nên dùng `import` hoặc `require()` tùy vào framework hiện tại, tránh lỗi không tương thích và cấu hình phức tạp.
Ví dụ Express.js sử dụng `require()` theo mặc định, do đó project cũng nên dùng `require()` tương ứng.

#### Node.js with TypeScript

Nên sử dụng `import` để nhập thư viện trong các project TypeScript.
TypeScript biên dịch các lệnh gọi `import` thành `require()` hoặc giữ nguyên tùy vào cấu hình `tsconfig.json`.

```ts
import {} from 'read-vietnamese-number'
```

Project vẫn hoạt động khi sử dụng `require()`, tuy nhiên IntelliSense (gợi ý code) trong VS Code có thể không hoạt động ổn định.

**Chú ý:** TypeScript xử lý `import` không tương đương với ESM tiêu chuẩn.