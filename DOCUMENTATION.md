# Tetris (Pure Matrix Transform) — Tài liệu mã nguồn

Tệp này là tài liệu chi tiết cho project `tetris.cpp` (Tetris - Pure Matrix Architecture). Nội dung trình bày chức năng từng module, luồng hoạt động chính, giải thích các phần logic quan trọng, và phần cuối tập trung phân tích các phép biến đổi ma trận (ma trận ban đầu, sau khi chuyển đổi và ví dụ số).

> Lưu ý: tài liệu hướng tới người đọc có nền tảng C/C++ cơ bản và hiểu khái niệm ma trận/véc-tơ. Tôi giải thích các chỗ có thể gây khó cho người mới bắt đầu.

---

**Nội dung**

- **Tổng quan**
- **Cách build & chạy**
- **Module: Config**
- **Module: Math (Vec2, Mat3 và thao tác ma trận)**
- **Module: Color**
- **Module: Tetromino (Piece, Block, PieceFactory)**
- **Module: Board (GameBoard)**
- **Module: BlockFont (Text bằng block)**
- **Module: Renderer (vẽ màn hình, block, text)**
- **Module: GameEngine (luồng game, xử lý input, logic rơi/khóa/mất dòng)**
- **Hàm chính và callbacks GLUT**
- **Phân tích chi tiết: Ma trận 3x3 và ví dụ số**
- **Ghi chú, mẹo và câu hỏi thường gặp**

---

**Tổng quan**

Project này triển khai Tetris bằng cách biểu diễn vị trí các ô (block) và các phép biến đổi (dịch, xoay, tỉ lệ) bằng ma trận 3x3 (transform). Không dùng hệ tọa độ lưới rời rạc nội bộ; thay vào đó mỗi block có vị trí local (Vec2) và một ma trận transform chung cho mảnh (Piece.transform). Vị trí thế giới (world position) của block được tính bằng cách áp ma trận lên local position.

Ưu điểm của cách này: rõ ràng về toán học, dễ kết hợp nhiều phép biến đổi bằng nhân ma trận, thuận tiện cho hiển thị và tiền xử lý (preview, rotate around center...).

---

**Cách build & chạy**

Trên Windows với MinGW/MSYS2 và freeglut đã cài đặt, bạn có thể biên dịch bằng lệnh (đã có task trong workspace):

```bash
g++ tetris.cpp -o tetris -lGL -lGLU -lglut
```

Hoặc dùng task có sẵn trong VSCode (Debug/Build task) như `C/C++: g++.exe build active file`.

Sau khi chạy, một cửa sổ GLUT sẽ hiện lên và game bắt đầu tự spawn piece.

---

**Module: Config**

Tập hợp hằng số cấu hình dùng khắp project.

- `BOARD_W`, `BOARD_H`: chiều rộng/chiều cao bảng (10x20 kiểu Tetris).
- `CELL`: kích thước mỗi ô khi vẽ (pixel).
- `WINDOW_W`, `WINDOW_H`: kích thước cửa sổ (tính từ `CELL`).
- `DEFAULT_DROP_INTERVAL`: thời gian rơi mặc định (ms) — dùng `glutTimerFunc`.
- `PANEL_X_OFFSET`, `PANEL_PREVIEW_SCALE`: tham số hiển thị panel bên phải.
- `COLLISION_EPSILON`: khoảng cách tối thiểu để coi hai block trùng chỗ (do dùng không gian liên tục).

Giải thích: vì project dùng không gian liên tục (float) thay vì chỉ số ô nguyên, ta cần `COLLISION_EPSILON` để so sánh độ gần giống nhau (so sánh bằng float không an toàn).

---

**Module: Math (Vec2, Mat3 và thao tác ma trận)**

Đây là phần nền tảng quan trọng nhất.

- `struct Vec2 { float x,y; }` — véc-tơ 2D, có phép cộng/trừ và hàm `distance`.
- `struct Mat3 { float m[3][3]; }` — ma trận 3x3, lưu theo `m[row][col]`.

Hàm chính:

- `matIdentity()` trả về ma trận đơn vị 3x3.
- `matMul(const Mat3 &a, const Mat3 &b)` nhân hai ma trận 3x3.
- `matTranslate(tx, ty)` tạo ma trận dịch. Lưu ý implementation đặt `r.m[2][0] = tx; r.m[2][1] = ty;`.
- `matRotate(angleDeg)` tạo ma trận quay (sử dụng rad = deg -> rad). Thiết lập:

  r.m[0][0] = c; r.m[0][1] = -s;
  r.m[1][0] = s; r.m[1][1] = c;

- `matScale(sx, sy)` tạo ma trận tỉ lệ.
- `applyMat3(const Mat3 &m, const Vec2 &v)` áp ma trận lên véc-tơ 2D.

Quan trọng — convention (quy ước): code dùng row-vector convention, tức là véc-tơ hàng [x y 1] nhân bên trái ma trận 3x3 (v' = v \* M). Vì vậy khi viết `applyMat3` ta tính:

result.x = x*m[0][0] + y*m[1][0] + 1*m[2][0]
result.y = x*m[0][1] + y*m[1][1] + 1*m[2][1]

Vì thế ma trận dịch có dạng (theo hàng):

[1 0 0]
[0 1 0]
[tx ty 1]

Và nhân hàng [x y 1] \* T cho kết quả [x+tx, y+ty, 1].

Giải thích ngắn về thứ tự nhân: nếu bạn muốn áp dụng một phép biến đổi T sau phép biến đổi M_old, code làm `M_new = M_old * T`. Đây là một hệ quả của việc dùng hàng (row-vectors). Thứ tự nhân quan trọng khi chuỗi nhiều phép biến đổi (dịch, xoay, scale).

---

**Module: Color**

Định nghĩa enum màu cho 7 tetromino và hàm `getColorRGB`/`setGLColor` để thiết lập màu OpenGL.

---

**Module: Tetromino**

Chứa định nghĩa Block và Piece.

- `struct Block { Vec2 localPos; int color; Vec2 getWorldPos(const Mat3& transform) const; }`

  - `localPos` là tọa độ của block tham chiếu tới origin của piece (véc-tơ local), thường dùng các tọa độ nguyên như (-1,0) hoặc (0,1).
  - `getWorldPos` áp ma trận transform lên `localPos` để ra tọa độ thế giới.

- `class Piece`
  - chứa `vector<Block> blocks`, `int colorIndex` và `Mat3 transform`.
  - `getWorldPositions()` trả về danh sách Vec2 vị trí thế giới cho từng block.
  - `translate(dx, dy)`: tạo ma trận dịch T và làm `transform = matMul(transform, T);` (tức M_new = M_old \* T)
  - `rotate(angleDeg)`: xoay quanh tâm (center)
    - Lấy center = applyMat3(transform, Vec2(0,0)) — tâm hiện tại của piece trong không gian thế giới.
    - T1 = translate(-center) để tịnh tiến tâm về gốc.
    - R = rotation matrix.
    - T2 = translate(center) để trả lại vị trí.
    - combined = T1 _ R _ T2 (ghi chú: vì dùng hàm matMul là nhân ma trận, thứ tự viết là matMul(matMul(T1,R),T2)).
    - transform = transform \* combined.

Giải thích: cách này cho phép xoay quanh tâm hiện tại của piece (không phải origin của world). Thiết kế tâm rotation bằng applyMat3(transform, Vec2(0,0)) vì origin local của piece được xem là pivot.

- `PieceFactory` tạo 7 mẫu tetromino (I,O,T,S,Z,J,L) với các `Vec2` local positions. Khi cần spawn piece mới, gọi `createRandomPiece()`.

---

**Module: Board (GameBoard)**

GameBoard không lưu mảng 2D theo ô, mà lưu `vector<LockedBlock>` gồm vị trí float (Vec2) và màu. Điều này cho phép giữ mô hình liên tục.

Các hàm chính:

- `canPlace(const Piece &piece)`

  - Lấy all world positions của piece.
  - Với mỗi vị trí `pos`, kiểm tra:

    - ranh giới: pos.x < -0.01f || pos.x >= BOARD_W => không đặt được (trái/phải)
    - pos.y >= BOARD_H => vượt trần => không đặt được
    - nếu pos.y >= 0 thì so khớp với từng `lockedBlocks` bằng `overlaps(pos, locked.position)` (khoảng cách < COLLISION_EPSILON)

  - `overlaps` dùng distance < COLLISION_EPSILON do float.

- `lockPiece(const Piece &piece)`

  - Chuyển các vị trí trong piece thành `LockedBlock` và push vào `lockedBlocks` (chỉ nếu trong vùng hợp lệ).

- `clearLines()`
  - Thu thập danh sách các `y` (rounded) tồn tại trong `lockedBlocks`.
  - Với mỗi y, đếm số block có `fabs(block.position.y - y) < 0.5f`.
  - Nếu có dòng `count >= BOARD_W`, coi là full line.
  - Loại bỏ các block trong full lines, và dịch xuống các block phía trên (shift) bằng cách tính số full lines nằm dưới mỗi block (nếu y_full > block.position.y thì shift++).
  - Cập nhật điểm theo số dòng (1 -> 100, 2 -> 300, 3 -> 500, 4 -> 800) và trả về số dòng đã clear.

Ghi chú: Hệ toán dùng `round` và ngưỡng 0.5 để gom những tọa độ float xấp xỉ thành chỉ số ô nguyên. Vì dùng không gian liên tục, cách này tương đương "group by integer row".

---

**Module: BlockFont (Text bằng block)**

Định nghĩa các glyph (chữ) như một tập các cell (Vec2). Mỗi ký tự được vẽ bằng một số block vuông đặt theo ô (cell.x, cell.y). `drawBlockGlyph` áp ma trận M và vẽ các ô. Dùng cho chữ GAME/OVER lớn.

---

**Module: Renderer**

Chịu trách nhiệm vẽ bảng, các block, panel bên phải và chữ.

- `drawBlockAt(worldPos, colorIdx)`

  - Chuyển worldPos (tính theo ô, ví dụ (3,5)) thành tọa độ pixel: `x = worldPos.x * CELL`, `y = (BOARD_H - worldPos.y) * CELL`.
  - Vì tọa độ OpenGL dùng bottom-left là (0,0) và code muốn y tăng lên trên, nên nhân bằng `BOARD_H - worldPos.y` để map hệ toạ độ thế giới sang toạ độ màn hình đúng.

- `drawBoard()` vẽ nền, lưới, các locked blocks và currentPiece.

- `drawSidePanel()` vẽ vùng preview next piece (dựa vào block.localPos của `nextPiece`), điểm, controls, và GAME OVER animation.

Ghi chú: `drawBlockGlyph` vẽ mỗi cell trong glyph bằng cách áp ma trận M được truyền (để có thể đặt/scale chữ dễ dàng).

---

**Module: GameEngine (Game)**

Chứa logic cao cấp: quản lý `GameBoard board`, `Piece currentPiece`, `Piece nextPiece`, `PieceFactory`, `GameRenderer renderer`, `dropInterval`.

Các hàm chính:

- `spawnPiece()`

  - Nếu `nextPiece` rỗng thì tạo piece ngẫu nhiên, ngược lại dùng `nextPiece` làm `currentPiece`.
  - Đặt `currentPiece.transform = Identity` sau đó `translate(BOARD_W/2.0f, 1.0f)` để spawn gần giữa trên.
  - Tạo `nextPiece = createRandomPiece()` và kiểm tra `board.canPlace(currentPiece)` — nếu false => `board.setGameOver(true)`.

- `tryMove(dx,dy)`:

  - Sao chép `currentPiece` sang `testPiece`, dịch thử, gọi `board.canPlace(testPiece)`; nếu hợp lệ thì commit thay đổi.

- `tryRotate()`:

  - Sao chép `currentPiece` sang `testPiece` và gọi `testPiece.rotate(90.0f)`.
  - Nếu `board.canPlace(testPiece)` hợp lệ thì commit.
  - Nếu không, thử "wall kick" bằng các dịch ngang `k = -1,1,-2,2` (thử di chuyển trái/phải), nếu một option hợp lệ thì commit.

- `softDrop()` và `hardDrop()`:

  - `softDrop` thử dịch xuống (y+1). Nếu không đặt được => lockPiece + clearLines + spawnPiece.
  - `hardDrop` lặp tới khi không thể dịch xuống nữa, sau đó lock + clear + spawn.

- Input handlers mapping tới các hàm trên.

Luồng thời gian: `timerFunc` gọi `gameInstance->update()` định kỳ theo `dropInterval` (DEFAULT_DROP_INTERVAL) => `softDrop()` thực hiện rơi tự động.

---

**Hàm chính và callbacks GLUT**

- `main()`:

  - seed `srand(time(nullptr))` để rand() khác nhau mỗi lần.
  - tạo `gameInstance = new GameEngine::Game();`
  - init GLUT (window, các callback `display`, `reshape`, `keyboard`, `specialKey`, `timerFunc`)
  - `BlockFont::init()` để khởi tạo glyphs.

- `display()` gọi `gameInstance->render()`.
- `timerFunc` gọi `gameInstance->update()` và đăng ký lại `glutTimerFunc`.
- `specialKey` xử lý 4 phím mũi tên (trái/phải/xuống/lên).
- `keyboard` xử lý space (hard drop), r (restart), esc (thoát).

---

**Phân tích chi tiết: Ma trận 3x3 và ví dụ số**

Đây là phần mà bạn yêu cầu tập trung: giải thích phép chuyển đổi ma trận (ban đầu và sau khi chuyển đổi). Tôi trình bày công thức ma trận, sau đó cho ví dụ số cụ thể để thấy ảnh hưởng lên một block.

Quy ước ma trận trong code:

- Ma trận lưu theo `m[row][col]`.
- Véc-tơ được biểu diễn dạng hàng: v = [x y 1].
- Áp dụng transform: v' = v \* M.

Ma trận căn bản:

- Identity (I):

  [1 0 0]
  [0 1 0]
  [0 0 1]

- Translate(tx,ty) (theo code):

  T = [1 0 0]
  [0 1 0]
  [tx ty 1]

  Khi nhân hàng v = [x y 1] với T:

  x' = x*1 + y*0 + 1*tx = x + tx
  y' = x*0 + y*1 + 1*ty = y + ty

- Rotate(angle) (code tạo bằng c=cos(rad), s=sin(rad)):

  R = [ c -s 0]
  [ s c 0]
  [ 0 0 1]

  Với v = [x y 1],

  x' = x*c + y*s
  y' = x*(-s) + y*c

  Lưu ý: công thức này hơi khác dấu so với hình dung quen thuộc nếu bạn quen với column-vector (công thức chuẩn column-vector cho rotation là x' = x*c - y*s, y' = x*s + y*c). Sự khác biệt đến từ việc dùng row-vector và cách đặt các phần tử trong ma trận.

Ví dụ số 1 — Dịch đơn giản:

- Giả sử block local = (1, 2). Với `transform = Identity` => world = (1,2).
- Gọi `translate(3, -1)` => tạo T với tx=3, ty=-1 và làm `transform = transform * T` => transform = T.
- Apply: v' = [1 2 1] \* T => x' = 1 + 3 = 4; y' = 2 + (-1) = 1 => world = (4,1).

Ví dụ số 2 — Xoay quanh origin local (gốc local):

- local point P = (1,0).
- `transform = Identity`.
- `rotate(90)` — angleDeg=90 -> c=0, s=1.

  R = [0 -1 0]
  [1 0 0]
  [0 0 1]

  Áp v' = [1 0 1] \* R:

  x' = 1*0 + 0*1 + 1*0 = 0
  y' = 1*(-1) + 0*0 + 1*0 = -1

  Kết luận: P (1,0) -> P' (0,-1) theo quy ước trong code.

Ví dụ số 3 — Xoay quanh center của piece (xoay quanh pivot không phải origin):

- Giả sử piece có center ở C = (4, 5) (thế giới). Muốn xoay block local L quanh C.
- Đoạn code làm: T1 = translate(-C), R, T2 = translate(C), combined = T1 _ R _ T2, transform = transform \* combined.

  Ý nghĩa: để xoay quanh C, ta dịch C về origin (T1), xoay R quanh origin, rồi dịch trả lại (T2).

Ví dụ số cụ thể:

- Block local (1,0) trong piece mà center (thế giới) = (4,5) và transform hiện tại = Identity nhưng chú ý: center = applyMat3(transform, Vec2(0,0)) => nếu transform = Identity thì center = (0,0) — để minh hoạ, giả sử transform đã dịch piece đến (4,5) bằng `translate(4,5)`.

  1. transform ban đầu = T_center = translate(4,5) => ma trận:

     [1 0 0]
     [0 1 0]
     [4 5 1]

  2. Muốn xoay 90 độ quanh center thực:

     T1 = translate(-4,-5)
     R = rotation(90)
     T2 = translate(4,5)

     combined = T1 _ R _ T2

  3. apply cho local point p_local = (1,0):

     world_before = applyMat3(transform, p_local) = [1 0 1] \* T_center = (1+4, 0+5) = (5,5)

     Sau khi combined được nhân lên transform, bạn sẽ nhận world_after = rotate (về quanh (4,5)): (5,5) -> (5,4) (theo quy ước xoay code). Bạn có thể tính chính xác bằng cách nhân ma trận với vector hàng.

Ghi chú về dấu (orientation): Vì phép xoay trong code dùng ma trận như trên, hướng xoay có thể ngược so với trực giác nếu bạn quen hệ column-vector. Khi test, quan sát hướng xoay thực tế (bấm rotate) để biết chiều xoay (một số dự án dùng -angle để thay đổi chiều xoay).

---

**Ghi chú, mẹo và câu hỏi thường gặp**

- Tại sao dùng float cho vị trí thay vì int? Vì thiết kế dựa trên ma trận liên tục — dễ hỗ trợ animation mượt, tweening, scale.
- Tại sao đặt translation ở `m[2][0]`, `m[2][1]`? Vì dùng row-vector convention và lưu ma trận theo `m[row][col]`.
- Nếu muốn chuyển sang column-vector (tức x' = M \* v_column), bạn cần đảo cách lưu ma trận hoặc đảo công thức `applyMat3` và cách tạo ma trận translate/rotate.
- Wall kick: cách triển khai đơn giản (dịch ±1 hoặc ±2) chứ không theo SRS chuẩn.
- Clear lines: do lưu vị trí float, code gom bởi `round` và ngưỡng 0.5; nếu bạn thấy mismatch, có thể cần chuẩn hoá vị trí locked block về integer grid khi lock (ví dụ `position.x = round(position.x); position.y = round(position.y);`).

---

Nếu bạn muốn, tôi có thể:

- Mở rộng tài liệu bằng sơ đồ minh họa (ASCII hoặc ảnh nhỏ) cho từng phép biến đổi.
- Thêm ví dụ chi tiết hơn cho từng tetromino (tọa độ local -> vị trí sau rotate/translate).
- Viết phiên bản ngắn gọn hơn (tóm tắt) để in ra README.

Bạn muốn tôi cập nhật thêm phần nào trong file này (ví dụ: bảng tra cứu ma trận, ảnh minh hoạ, hoặc chuyển sang convention column-vector)?

---

Tệp này đã được thêm vào dự án: `DOCUMENTATION.md`.
