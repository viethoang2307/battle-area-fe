# Đặc tả yêu cầu phần mềm — Battle Arena

**Phiên bản:** 1.0  
**Trạng thái:** Đề xuất cho MVP  
**Frontend:** React · **Backend:** Java · **Giao tiếp:** WebSocket  
**Mục đích học tập:** Java networking và multithreading

## 1. Giới thiệu

Battle Arena là game chiến đấu thời gian thực trên trình duyệt. Người chơi tạo hoặc tham gia phòng, điều khiển nhân vật trong đấu trường và chiến đấu với nhau. Dự án dùng để thực hành kết nối nhiều client, thiết kế giao thức, xử lý bất đồng bộ, đồng bộ trạng thái, game loop, executor và hàng đợi, cũng như xử lý lỗi mạng.

### 1.1 Phạm vi MVP

- Nhập tên, tạo phòng hoặc tham gia bằng mã; mỗi phòng có 2–4 người chơi.
- Chủ phòng bắt đầu trận; di chuyển bằng WASD, ngắm và tấn công bằng chuột.
- Java server xử lý trạng thái, va chạm, sát thương, kết quả và ngắt kết nối.
- Hiển thị kết quả và cho phép chơi lại.

Ngoài phạm vi MVP: tài khoản, database, lịch sử đấu, bảng xếp hạng, ghép trận tự động, chat, bot, spectator đầy đủ, nhiều bản đồ hoặc vũ khí, điều khiển cảm ứng, khôi phục phiên và mở rộng nhiều server.

### 1.2 Thuật ngữ

| Thuật ngữ | Ý nghĩa |
|---|---|
| Client | Ứng dụng React trong trình duyệt |
| Server | Ứng dụng Java quản lý kết nối, phòng và trận |
| Lobby | Màn hình chờ trước trận |
| Room | Phòng chứa người chơi và một trận đấu |
| Host | Người tạo phòng hoặc người được chuyển quyền chủ phòng |
| Tick | Một lần server cập nhật trạng thái game |
| Snapshot | Bản trạng thái server gửi cho client |
| Input | Hành động điều khiển do client gửi |
| Projectile | Viên đạn do người chơi bắn ra |
| Server-authoritative | Server quyết định trạng thái và kết quả hợp lệ |

## 2. Tổng quan

React hiển thị giao diện, nhận thao tác và vẽ game. Java server xác thực hành động, cập nhật trạng thái và quyết định kết quả. Một kết nối chỉ tham gia tối đa một phòng. Trạng thái phòng lưu trong bộ nhớ và mất khi server khởi động lại. Người chơi dùng máy tính có bàn phím và chuột; có thể mở nhiều tab để kiểm thử.

```mermaid
flowchart LR
    P1[React client 1] <-->|WebSocket + JSON| WS[Java WebSocket server]
    P2[React client 2] <-->|WebSocket + JSON| WS
    WS --> RM[Room manager]
    RM --> R1[Room A: queue + game loop]
    RM --> R2[Room B: queue + game loop]
```

Luồng chính: người chơi nhập tên và tạo phòng; chia sẻ mã để người khác tham gia; host bắt đầu khi đủ người; client gửi input, server cập nhật và gửi snapshot; khi trận kết thúc, client hiển thị kết quả và host có thể đưa phòng về lobby.

```mermaid
stateDiagram-v2
    [*] --> Home
    Home --> Connecting: Tạo hoặc tham gia phòng
    Connecting --> Lobby: Thành công
    Connecting --> Home: Thất bại
    Lobby --> Playing: Host bắt đầu
    Playing --> Results: Trận kết thúc
    Results --> Lobby: Chơi lại
    Lobby --> Home: Rời phòng
    Playing --> Home: Rời phòng hoặc mất kết nối
    Results --> Home: Rời phòng
```

## 3. Yêu cầu chức năng

Mức ưu tiên: **Must** cần có trong MVP; **Should** nên có sau khi luồng chính hoạt động.

### 3.1 Kết nối và tên người chơi

| ID | Yêu cầu | Ưu tiên |
|---|---|---|
| FR-001 | Nhập tên trước khi tạo hoặc tham gia phòng. | Must |
| FR-002 | Tên sau khi bỏ khoảng trắng đầu/cuối có 1–16 ký tự. | Must |
| FR-003 | Server kiểm tra lại tên, kể cả khi client đã kiểm tra. | Must |
| FR-004 | Cho phép tên trùng trong phòng; phân biệt bằng ID. | Must |
| FR-005 | Hiển thị trạng thái đang kết nối, thành công hoặc lỗi. | Must |
| FR-006 | Khi kết nối đóng, thông báo và cho phép quay về màn hình chính. | Must |

### 3.2 Phòng và lobby

| ID | Yêu cầu | Ưu tiên |
|---|---|---|
| FR-010 | Người chơi có thể tạo phòng. | Must |
| FR-011 | Server tạo mã phòng gồm 6 ký tự chữ và số; nhập không phân biệt hoa/thường. | Must |
| FR-012 | Mã là duy nhất trong các phòng đang tồn tại. | Must |
| FR-013 | Người chơi tham gia bằng mã hợp lệ. | Must |
| FR-014 | Tối đa 4 người mỗi phòng. | Must |
| FR-015 | Cần ít nhất 2 người để bắt đầu. | Must |
| FR-016 | Từ chối tham gia nếu phòng không tồn tại, đã đầy hoặc không ở lobby. | Must |
| FR-017 | Hiển thị lỗi cụ thể khi không vào được phòng. | Must |
| FR-018 | Người tạo phòng là host ban đầu. | Must |
| FR-019 | Hiển thị danh sách người chơi và đánh dấu host. | Must |
| FR-020 | Host có thể sao chép mã phòng. | Should |
| FR-021 | Một kết nối không đồng thời ở nhiều phòng. | Must |
| FR-030 | Lobby hiển thị mã, danh sách và số người. | Must |
| FR-031 | Chỉ host được yêu cầu bắt đầu trận. | Must |
| FR-032 | Nút bắt đầu chỉ khả dụng với host khi có 2–4 người. | Must |
| FR-033 | Server kiểm tra quyền host và số người trước khi bắt đầu. | Must |
| FR-034 | Khi trận bắt đầu, server thông báo mọi client trong phòng. | Must |
| FR-035 | Khi danh sách phòng thay đổi, server gửi trạng thái mới. | Must |

Khi host rời phòng, quyền host chuyển cho người còn lại tham gia sớm nhất. Nếu phòng không còn người, server xóa phòng. Rời phòng trong trận tính là bị loại; trận tiếp tục nếu còn ít nhất hai người sống. Nếu còn đúng một người sống, người đó thắng; nếu không còn ai sống, kết quả hòa. Nếu không còn người trong phòng, trận kết thúc và phòng được xóa.

### 3.3 Di chuyển và ngắm

| ID | Yêu cầu | Ưu tiên |
|---|---|---|
| FR-040 | Di chuyển bằng WASD. | Must |
| FR-041 | Ngắm theo con trỏ chuột trong arena. | Must |
| FR-042 | Client gửi input; vị trí chính thức do server quyết định. | Must |
| FR-043 | Server cập nhật vị trí theo input, tốc độ và thời gian tick. | Must |
| FR-044 | Di chuyển chéo không nhanh hơn theo một trục. | Must |
| FR-045 | Nhân vật không ra ngoài ranh giới arena. | Must |
| FR-046 | Khi cửa sổ mất focus, client ngừng giữ phím và gửi input dừng nếu còn kết nối. | Must |
| FR-047 | Server dừng di chuyển nếu input quá thời hạn. | Must |

Đề xuất ban đầu: client gửi input tối đa 20 lần/giây khi trạng thái thay đổi hoặc cần duy trì; server dừng di chuyển nếu không nhận input trong 500 ms. Có thể điều chỉnh sau đo thực tế.

### 3.4 Chiến đấu

| ID | Yêu cầu | Ưu tiên |
|---|---|---|
| FR-050 | Tấn công bằng chuột trái. | Must |
| FR-051 | Server tạo projectile theo vị trí và hướng ngắm hợp lệ. | Must |
| FR-052 | Server giới hạn tốc độ bắn bằng cooldown. | Must |
| FR-053 | Server kiểm tra va chạm projectile với người chơi khác. | Must |
| FR-054 | Projectile không gây sát thương cho người bắn. | Must |
| FR-055 | Projectile biến mất khi trúng người, ra ngoài arena hoặc hết hạn. | Must |
| FR-056 | Server trừ máu khi xác nhận va chạm hợp lệ. | Must |
| FR-057 | Hết máu thì bị loại, không thể di chuyển hoặc tấn công. | Must |
| FR-058 | Client hiển thị máu và trạng thái sống/bị loại. | Must |
| FR-059 | Người bị loại tiếp tục nhìn trận đến khi kết thúc hoặc rời phòng. | Must |

### 3.5 Kết thúc, chơi lại và ngắt kết nối

| ID | Yêu cầu | Ưu tiên |
|---|---|---|
| FR-060 | Còn đúng một người sống: server xác định người đó thắng. | Must |
| FR-061 | Không còn người sống: kết quả hòa. | Must |
| FR-062 | Hiển thị người thắng hoặc thông báo hòa. | Must |
| FR-063 | Khi trận kết thúc, server ngừng xử lý input chiến đấu của trận. | Must |
| FR-064 | Host có thể đưa phòng về lobby để chơi lại. | Must |
| FR-065 | Trận mới khởi tạo lại máu, vị trí, projectile và trạng thái sống. | Must |
| FR-070 | Khi kết nối đóng, server xóa người chơi khỏi phòng. | Must |
| FR-071 | Server thông báo người chơi còn lại. | Must |
| FR-072 | Ngắt kết nối trong trận tính là bị loại ngay. | Must |
| FR-073 | MVP không khôi phục nhân vật khi kết nối lại; người chơi phải tham gia lại từ lobby. | Must |
| FR-074 | Khi server không phản hồi hoặc không thể kết nối, hiển thị lỗi dễ hiểu. | Must |

## 4. Quy tắc và thông số game

Các giá trị sau là đề xuất ban đầu để thử nghiệm, có thể cân chỉnh:

| Thông số | Giá trị |
|---|---:|
| Kích thước thế giới | 1.000 × 600 đơn vị |
| Người chơi mỗi phòng | 2–4 |
| Máu ban đầu | 100 |
| Tốc độ di chuyển | 180 đơn vị/giây |
| Bán kính nhân vật | 18 đơn vị |
| Sát thương mỗi projectile | 20 |
| Tốc độ projectile | 450 đơn vị/giây |
| Bán kính projectile | 5 đơn vị |
| Thời gian tồn tại projectile | 2 giây |
| Cooldown bắn | 400 ms |
| Game loop | 20 tick/giây |
| Snapshot | 20 lần/giây |
| Timeout input | 500 ms |

Server đặt người chơi tại các điểm xuất phát cố định gần góc arena, nằm hoàn toàn trong bản đồ. Nhân vật có 100 máu; danh sách projectile ban đầu rỗng. MVP không có vật cản. Nhân vật và projectile là hình tròn; projectile chỉ gây sát thương một lần. Người chơi có thể đi xuyên nhau. Phải xét đường đi projectile giữa hai tick để tránh xuyên mục tiêu. Còn một người sống thì người đó thắng; nếu không còn ai sống sau khi xử lý sự kiện trong cùng tick thì hòa. MVP không giới hạn thời gian trận.

## 5. Giao diện

- **Màn hình chính:** tên game, ô nhập tên, tạo phòng, nhập mã, tham gia, trạng thái kết nối và lỗi. Client kiểm tra để phản hồi nhanh; server xác thực lại.
- **Lobby:** mã phòng và sao chép, danh sách người chơi, đánh dấu host, số người, nút bắt đầu cho host, rời phòng và thông báo khi chưa đủ người.
- **Trận đấu:** arena Canvas trong React, nhân vật, projectile, ranh giới, tên, thanh máu, phân biệt nhân vật hiện tại, điều khiển, trạng thái kết nối và thông báo bị loại. Canvas co giãn đúng tỷ lệ; vị trí chuột được chuyển chính xác sang tọa độ game.
- **Kết quả:** người thắng hoặc hòa, danh sách người tham gia, nút chơi lại cho host và rời phòng.

## 6. Giao thức client–server

WebSocket sử dụng JSON UTF-8. Mỗi message là một đối tượng JSON. Server xử lý JSON sai mà không dừng server hoặc ảnh hưởng phòng khác; loại message không hỗ trợ được bỏ qua hoặc báo lỗi. Địa chỉ WebSocket được cấu hình qua biến môi trường, ví dụ local `VITE_WS_URL=ws://localhost:8080/ws`; endpoint và port sẽ chốt khi tạo backend.

```json
{ "type": "MESSAGE_TYPE", "requestId": "optional-request-id", "payload": {} }
```

`requestId` tùy chọn, dùng ghép yêu cầu với phản hồi. Các message client gửi:

| Type | Mục đích | Payload chính |
|---|---|---|
| `CREATE_ROOM` | Tạo phòng | `playerName` |
| `JOIN_ROOM` | Tham gia | `playerName`, `roomCode` |
| `LEAVE_ROOM` | Rời phòng | Không bắt buộc |
| `START_GAME` | Bắt đầu | Không bắt buộc |
| `PLAYER_INPUT` | Điều khiển | `sequence`, `moveX`, `moveY`, `aimX`, `aimY`, `attack` |
| `RETURN_TO_LOBBY` | Về lobby | Không bắt buộc |
| `PING` | Kiểm tra kết nối/độ trễ | `clientTime` |

```json
{
  "type": "PLAYER_INPUT",
  "payload": { "sequence": 128, "moveX": 1, "moveY": 0, "aimX": 740, "aimY": 320, "attack": true }
}
```

`sequence` là số nguyên không âm tăng dần; input cũ hoặc trùng có thể bị bỏ qua. `moveX`, `moveY` chỉ nhận -1, 0 hoặc 1. Tọa độ ngắm phải là số hữu hạn và được server giới hạn khi xử lý. `attack` là boolean; server kiểm tra trạng thái sống và cooldown. Server không tin máu, vị trí hoặc sát thương do client khai báo.

| Type server gửi | Mục đích | Dữ liệu chính |
|---|---|---|
| `ROOM_JOINED` | Xác nhận vào phòng | `roomCode`, `playerId` |
| `ROOM_STATE` | Cập nhật lobby | Host, người chơi, trạng thái |
| `GAME_STARTED` | Bắt đầu trận | ID trận, cấu hình arena |
| `GAME_STATE` | Snapshot | Tick, người chơi, projectile |
| `GAME_OVER` | Kết thúc | Kết quả và người thắng nếu có |
| `PLAYER_LEFT` | Người chơi rời | `playerId` |
| `ERROR` | Lỗi yêu cầu | Mã lỗi và thông điệp |
| `PONG` | Phản hồi ping | `clientTime`, thời gian server nếu cần |

```json
{
  "type": "GAME_STATE",
  "payload": {
    "matchId": "match-123", "tick": 248,
    "players": [{ "id": "player-1", "name": "Hoang", "x": 180.5, "y": 300, "aimX": 600, "aimY": 300, "health": 80, "alive": true }],
    "projectiles": [{ "id": "projectile-1", "ownerId": "player-1", "x": 210, "y": 300 }]
  }
}
```

Mã lỗi: `INVALID_MESSAGE` (message sai), `INVALID_NAME`, `ROOM_NOT_FOUND`, `ROOM_FULL`, `ROOM_NOT_JOINABLE`, `ALREADY_IN_ROOM`, `NOT_IN_ROOM`, `NOT_HOST`, `NOT_ENOUGH_PLAYERS`, `INVALID_ROOM_STATE`, `RATE_LIMITED`, `INTERNAL_ERROR` (không tiết lộ chi tiết nội bộ).

## 7. Multithreading và đồng bộ

Mỗi room có một luồng xử lý logic tuần tự sở hữu trạng thái. Luồng WebSocket không sửa trực tiếp vị trí, máu hay projectile mà đưa command vào hàng đợi room. Game loop lấy command và cập nhật theo tick. Tạo/xóa room và ánh xạ connection–room phải được đồng bộ. Có thể dùng scheduler hoặc executor phù hợp, miễn command trong cùng room không sửa trạng thái đồng thời.

Thứ tự tick: (1) lấy command trong giới hạn xử lý; (2) kiểm tra và cập nhật input; (3) cập nhật vị trí; (4) xử lý bắn; (5) cập nhật projectile và va chạm; (6) áp dụng sát thương; (7) kiểm tra kết thúc; (8) tạo snapshot nhất quán và gửi.

| ID | Yêu cầu |
|---|---|
| CON-001 | Hai command cùng room không đồng thời sửa trạng thái room. |
| CON-002 | Lỗi một room không làm dừng room khác. |
| CON-003 | Hàng đợi có giới hạn hoặc kiểm soát để tránh tăng bộ nhớ vô hạn. |
| CON-004 | Input di chuyển có thể gộp theo người; command quản lý phòng xử lý theo thứ tự phù hợp. |
| CON-005 | Client nhận chậm không chặn game loop vô thời hạn. |
| CON-006 | Xóa phòng phải dọn tác vụ và tài nguyên liên quan. |
| CON-007 | Khi server dừng, đóng executor và kết nối có kiểm soát. |
| CON-008 | Không giữ lock dùng chung trong thao tác mạng có thể chậm. |

Nếu dùng thread riêng cho mỗi room, phải có giới hạn số room cấu hình được. Đây là phương án dễ quan sát khi học, chưa mặc định phù hợp cho quy mô lớn.

## 8. Mô hình dữ liệu

| Đối tượng | Thuộc tính |
|---|---|
| Player | `id`, `name`, `connectionId`, `x`, `y`, `aimX`, `aimY`, `health`, `alive`, `lastInputSequence`, `lastInputAt`, `lastShotAt` |
| Room | `code`, `hostPlayerId`, `state` (`LOBBY`, `PLAYING`, `RESULTS`), `players` theo thứ tự tham gia, `matchId`, `inputQueue` |
| Projectile | `id`, `ownerId`, `x`, `y`, `velocityX`, `velocityY`, `createdAt`, `expiresAt` |
| MatchResult | `matchId`, `outcome` (`WIN`, `DRAW`), `winnerId` có thể null, `finishedAt` |

## 9. Yêu cầu phi chức năng

| ID | Yêu cầu |
|---|---|
| NFR-001 | Chạy trên phiên bản hiện hành của Chrome, Edge và Firefox desktop. |
| NFR-002 | Hỗ trợ tối thiểu 10 phòng đồng thời, tối đa 4 người/phòng, trong kiểm thử local. |
| NFR-003 | Mục tiêu 20 tick/giây; ghi nhận độ trễ tick khi quá tải. |
| NFR-004 | Mạng local ổn định: mục tiêu input tới snapshot tương ứng dưới 200 ms với ít nhất 95% mẫu trong bài kiểm thử tải MVP. |
| NFR-005 | Kết nối lỗi, message sai hoặc client rời phòng không làm server dừng. |
| NFR-006 | Server kiểm tra kích thước và tần suất message; giới hạn được cấu hình và ghi trong tài liệu vận hành. |
| NFR-007 | Log kết nối, tạo/vào/rời phòng, bắt đầu/kết thúc trận và lỗi. |
| NFR-008 | Không cần log toàn bộ input hoặc thông tin nhạy cảm trong hoạt động bình thường. |
| NFR-009 | Frontend và backend có README hướng dẫn cài đặt, chạy local và cấu hình. |
| NFR-010 | Game logic cốt lõi kiểm thử được không cần trình duyệt. |

Các mục tiêu hiệu năng cần đo trong môi trường mô tả, không phải cam kết cho mọi thiết bị và mạng.

## 10. Cấu trúc dự kiến

Frontend `battle-area-fe`: `src/components` cho UI, `src/pages` cho màn hình, `src/game` cho Canvas/input/tọa độ, `src/network` cho WebSocket/message, `src/state` cho trạng thái; có `.env.example` và README.

Backend `battle-area-be`: `network` cho WebSocket/session/message, `room` cho room manager/command, `game` cho loop/luật/va chạm, `model` cho dữ liệu, và `src/test/java` cho kiểm thử. Framework WebSocket Java, phiên bản Java và công cụ build sẽ chốt ở bước thiết kế kỹ thuật. Game logic nên độc lập với framework.

## 11. Nghiệm thu

| ID | Kịch bản | Kết quả mong đợi |
|---|---|---|
| AT-001 | Tạo phòng với tên hợp lệ | Vào lobby, nhận mã, là host |
| AT-002 | Tham gia bằng mã hợp lệ | Xuất hiện trong danh sách mọi client |
| AT-003 | Phòng không tồn tại | Báo lỗi, không vào phòng |
| AT-004 | Người thứ năm tham gia | Từ chối `ROOM_FULL` |
| AT-005 | Người không phải host bắt đầu | Server từ chối |
| AT-006 | Host bắt đầu khi có một người | Server từ chối |
| AT-007 | Hai người di chuyển | Các client thấy trạng thái phù hợp snapshot |
| AT-008 | Di chuyển chéo | Không vượt tốc độ cơ bản |
| AT-009 | Bắn trúng đối thủ | Mất 20 máu, projectile biến mất |
| AT-010 | Gửi bắn liên tục | Cooldown 400 ms vẫn được áp dụng |
| AT-011 | Một người hết máu trong trận hai người | Người còn sống thắng; cả hai thấy kết quả |
| AT-012 | Mất kết nối trong trận | Người đó bị loại; phòng và kết quả cập nhật |
| AT-013 | Host rời lobby | Người còn lại tham gia sớm nhất trở thành host |
| AT-014 | Host chọn chơi lại | Phòng về lobby và có thể bắt đầu trận mới |
| AT-015 | JSON lỗi hoặc input sai | Từ chối/bỏ qua an toàn; server tiếp tục |
| AT-016 | Đóng tab khi giữ phím | Server xử lý ngắt kết nối |
| AT-017 | Mất focus khi còn kết nối | Nhân vật dừng |
| AT-018 | Hai phòng đang chơi | Hành động phòng này không thay đổi phòng kia |

Kiểm thử concurrency và tải: nhiều client gửi input cùng lúc; nhiều phòng bắt đầu/chạy/kết thúc đồng thời; rời phòng khi đang xử lý input; gửi vượt tần suất; client nhận chậm; tạo/xóa phòng nhiều lần và kiểm tra giải phóng tài nguyên. Đo tick duration, số room, số kết nối và thời gian input tới snapshot.

MVP hoàn thành khi mọi yêu cầu Must và AT-001–AT-018 đạt; chạy ít nhất 10 phòng trong bài kiểm thử local và ghi kết quả hiệu năng; FE/BE có hướng dẫn chạy từ môi trường sạch; người chơi hoàn thành trận từ tạo phòng đến chơi lại.

## 12. Lộ trình

1. **Nền tảng:** React và Java server chạy local, kết nối WebSocket.
2. **Phòng:** tạo/tham gia, lobby, host và rời phòng.
3. **Đồng bộ:** game loop, input, snapshot, di chuyển nhiều người.
4. **Chiến đấu:** projectile, va chạm, máu và loại người.
5. **Kết thúc:** kết quả, chuyển host, chơi lại.
6. **Kiểm thử:** mạng, concurrency, tải và README.

