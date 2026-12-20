# Máy tính bỏ túi — React + Vite

Ứng dụng máy tính bỏ túi viết bằng **React** và dựng bằng **Vite**. Hỗ trợ các phép tính cơ bản với giao diện gọn, quản lý trạng thái bằng React hooks (`useState`).

## Tính năng

- Cộng, trừ, nhân, chia và tính liên tiếp.
- Nhập số thập phân, xoá (C) và hiển thị biểu thức đang nhập.
- Giao diện phản hồi nhanh (Vite HMR khi phát triển).

## Chạy tại máy

```bash
npm install
npm run dev      # chạy bản phát triển
npm run build    # đóng gói bản production vào dist/
npm run preview  # xem thử bản đã build
```

## Công nghệ

- React
- Vite
- ESLint

## Cấu trúc

```
├── index.html
├── src/
│   ├── main.jsx     # điểm vào
│   ├── App.jsx      # logic và giao diện máy tính
│   ├── App.css, index.css
├── public/app_icon.png
├── package.json, vite.config.js, eslint.config.js
```
