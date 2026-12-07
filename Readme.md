# ChatAppSignalR

Backend API cho ứng dụng nhắn tin, xây dựng bằng ASP.NET Core Web API, MongoDB và SignalR. Dự án hỗ trợ xác thực JWT, trò chuyện trực tiếp/nhóm, phân trang tin nhắn và thông báo realtime.

## Công nghệ

- .NET 10
- ASP.NET Core Web API
- MongoDB với MongoDB.Driver
- SignalR
- JWT Bearer authentication
- Swagger / OpenAPI

## Yêu cầu

- .NET SDK 10
- MongoDB đang chạy và có thể truy cập từ ứng dụng

## Cấu hình

Ứng dụng đọc cấu hình MongoDB và JWT từ `appsettings.json` (hoặc `appsettings.Development.json` theo môi trường).

Các khóa cần cấu hình:

| Khóa | Ý nghĩa |
| --- | --- |
| `MongoDbSettings:ConnectionString` | Chuỗi kết nối MongoDB |
| `MongoDbSettings:DatabaseName` | Tên database |
| `MongoDbSettings:UsersCollectionName` | Collection người dùng |
| `MongoDbSettings:RefreshTokensCollectionName` | Collection refresh token |
| `MongoDbSettings:FriendsCollectionName` | Collection quan hệ bạn bè |
| `MongoDbSettings:ConversationsCollectionName` | Collection cuộc trò chuyện |
| `MongoDbSettings:MessagesCollectionName` | Collection tin nhắn |
| `Jwt:Issuer` | JWT issuer |
| `Jwt:Audience` | JWT audience |
| `Jwt:Key` | Khóa ký JWT đủ mạnh |

Mặc định, cấu hình MongoDB trỏ đến `mongodb://localhost:27017` và database `ChatAppDb`. Hãy thay khóa JWT mẫu bằng giá trị ngẫu nhiên, đủ dài; không dùng khóa mặc định hoặc lưu bí mật thật trong mã nguồn khi triển khai. Có thể ghi đè cấu hình bằng biến môi trường theo quy tắc phân cấp của .NET, ví dụ `Jwt__Key` và `MongoDbSettings__ConnectionString`.

## Chạy ứng dụng

Từ thư mục gốc của repository:

```powershell
dotnet restore .\ChatAppSignalR.sln
dotnet run --project .\ChatAppSignalR\ChatAppSignalR.csproj --launch-profile http
```

Theo launch profile `http`, API chạy tại `http://localhost:5035`. Trong môi trường Development, Swagger UI có tại:

```text
http://localhost:5035/swagger
```

Profile HTTPS cũng được cấu hình tại `https://localhost:7073`.

## Xác thực

Các API được đánh dấu bảo vệ yêu cầu access token trong header:

```http
Authorization: Bearer <access-token>
```

Đăng nhập trả về `accessToken` và thiết lập cookie `refreshToken`. API làm mới token nhận `RefreshToken` trong body. SignalR Hub cũng yêu cầu JWT; với kết nối Hub, client có thể truyền token qua query parameter `access_token`.

## API

Các endpoint có dấu **JWT** yêu cầu đăng nhập.

### Tài khoản — `/api/auth`

| Phương thức | Endpoint | Mô tả | Bảo vệ |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Tạo tài khoản | Không |
| `POST` | `/api/auth/login` | Đăng nhập, nhận access token | Không |
| `POST` | `/api/auth/refresh` | Làm mới access token | Không |
| `POST` | `/api/auth/logout` | Đăng xuất và thu hồi refresh token | Không |
| `GET` | `/api/auth` | Kiểm tra trạng thái xác thực | JWT |

Ví dụ đăng ký:

```json
{
  "username": "binh",
  "email": "binh@example.com",
  "password": "your-password",
  "avatarUrl": "https://example.com/avatar.png"
}
```

Ví dụ đăng nhập:

```json
{
  "email": "binh@example.com",
  "password": "your-password"
}
```

### Người dùng — `/api/users`

| Phương thức | Endpoint | Mô tả | Bảo vệ |
| --- | --- | --- | --- |
| `GET` | `/api/users/me` | Lấy thông tin người dùng hiện tại | JWT |
| `GET` | `/api/users/search?username=<từ-khóa>` | Tìm người dùng theo tên | JWT |
| `GET` | `/api/users` | Lấy danh sách người dùng khác | JWT |

### Cuộc trò chuyện — `/api/conversations`

| Phương thức | Endpoint | Mô tả | Bảo vệ |
| --- | --- | --- | --- |
| `GET` | `/api/conversations` | Lấy danh sách cuộc trò chuyện của người dùng | JWT |
| `POST` | `/api/conversations` | Tạo cuộc trò chuyện | JWT |
| `GET` | `/api/conversations/{conversationId}/messages` | Lấy tin nhắn theo cursor | JWT |
| `PATCH` | `/api/conversations/{conversationId}/seen` | Đánh dấu cuộc trò chuyện đã đọc | JWT |
| `POST` | `/api/conversations/{conversationId}/add-member` | Thêm thành viên vào nhóm | JWT |
| `DELETE` | `/api/conversations/{conversationId}/remove-member/{userId}` | Xóa thành viên khỏi nhóm | JWT |

Ví dụ tạo cuộc trò chuyện nhóm:

```json
{
  "isDirect": false,
  "groupName": "Nhóm dự án",
  "participantIds": ["user-id-1", "user-id-2"]
}
```

Endpoint lấy tin nhắn hỗ trợ `Cursor` (thời điểm cursor) và `Limit` từ 1 đến 100; mặc định `Limit` là 30.

### Tin nhắn — `/api/messages`

| Phương thức | Endpoint | Mô tả | Bảo vệ |
| --- | --- | --- | --- |
| `POST` | `/api/messages/direct` | Gửi tin nhắn trực tiếp | JWT |
| `POST` | `/api/messages/group` | Gửi tin nhắn trong nhóm | JWT |

Ví dụ gửi tin nhắn trực tiếp:

```json
{
  "recipientId": "recipient-user-id",
  "content": "Xin chào!",
  "imgUrl": null
}
```

Tin nhắn cần có ít nhất `content` hoặc `imgUrl`. Với tin nhắn nhóm, truyền `conversationId` thay cho `recipientId`.

### Kiểm tra mẫu

`GET /WeatherForecast` là endpoint mẫu do template ASP.NET Core tạo ra; endpoint này không yêu cầu JWT.

## SignalR

Hub realtime được đăng ký tại:

```text
/hubs/chat
```

Client cần xác thực bằng JWT. Khi dùng WebSocket hoặc Server-Sent Events, token có thể được gửi trong query `access_token`, ví dụ:

```text
/hubs/chat?access_token=<access-token>
```

Các sự kiện server gửi đến client:

| Sự kiện | Nội dung |
| --- | --- |
| `online-users` | Danh sách người dùng đang online, được cập nhật khi kết nối/ngắt kết nối |
| `new-message` | Tin nhắn mới cùng thông tin cuộc trò chuyện và số tin chưa đọc |
| `new-convo` | Cuộc trò chuyện mới |
| `conversation_seen` | Thông báo một thành viên đã đọc cuộc trò chuyện |

## Cấu trúc chính

```text
ChatAppSignalR/
├── Controllers/  # REST API
├── Data/         # Kết nối và truy cập MongoDB
├── DTOs/         # Request/response của API
├── Hubs/         # SignalR Hub và trạng thái online
├── Models/       # Các model MongoDB
├── Services/     # Nghiệp vụ ứng dụng
└── Settings/     # Cấu hình
```