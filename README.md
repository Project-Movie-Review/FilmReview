# FilmReview - Trang web chuyên review phim dành cho cộng đồng

![FilmReviewLogo](./assets/bia.png)
 FilmReview là một nền tảng trực tuyến giúp người dùng dễ dàng tìm kiếm, tra cứu thông tin chi tiết cũng như là đưa ra đánh giá của mình về phim. Với giao diện thân thiện và các tính năng thông minh, trang web cung cấp trải nghiệm nhanh chóng, tiện lợi và an toàn.

## Tính năng
- **Tìm kiếm và lọc phim**: Hỗ trợ tìm kiếm phim theo tiêu đề, cũng như lọc ra danh sách phim theo năm phát hành, đánh giá từ cộng đồng
- **Thông tin phim**: Người dùng xem thông tin chi tiết của bộ phim, đồng thời có thể thêm(xóa) phim vào watchlist hoặc đưa ra đánh giá về phim
- **Quản lý tài khoản cá nhân**: Người dùng có thể xem, cập nhật thông tin cá nhân và xem watchlist của bản thân

## Công nghệ sử dụng

### Frontend
- **React + Vite JS**
- **TailwindCSS + PostCSS**
- **Axios**
- **Vercel**: Công cụ deploy lên production

### Backend
- **Nest JS**
- **JWT**
- **Render**: Công cụ deploy lên production

### Cơ sở dữ liệu
- **MySQL**
- **Sequelize Typescript**
- **Railway**: Công cụ deploy lên production 

## Cài đặt và Chạy

### Yêu cầu
- Node.js 
- npm hoặc yarn

### Cài đặt dependencies
```bash
cd client 
npm install
```

### Chạy development server
```bash
cd client
npm run dev
```
Ứng dụng sẽ chạy tại `http://localhost:5173`

## Triển khai trên production
[Live Demo](https://fe-xcp5.vercel.app)