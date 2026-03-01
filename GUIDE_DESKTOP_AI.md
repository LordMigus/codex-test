# Hướng dẫn tạo ứng dụng AI cho máy tính có thể thao tác chuột và bàn phím

Tài liệu này mô tả cách xây một ứng dụng AI agent chạy trên máy cá nhân, có thể đọc màn hình và thực hiện thao tác chuột/bàn phím theo yêu cầu người dùng.

## 1) Mục tiêu sản phẩm (MVP)

Một MVP nên làm được:
- Nhận lệnh tiếng Việt (ví dụ: “mở Chrome và đăng nhập Gmail”).
- Chụp màn hình hiện tại và nhận diện phần tử UI (nút, textbox, menu).
- Lập kế hoạch hành động theo từng bước.
- Thực thi thao tác chuột/phím an toàn.
- Dừng ngay khi người dùng yêu cầu hoặc phát hiện rủi ro.

## 2) Kiến trúc đề xuất

Tách hệ thống thành 5 khối:

1. **Planner (LLM)**
   - Nhận mục tiêu người dùng + trạng thái hiện tại.
   - Xuất chuỗi hành động mức cao (vd: `click("Đăng nhập")`, `type("email")`).

2. **Perception (thị giác máy tính)**
   - Chụp màn hình định kỳ.
   - OCR + phát hiện thành phần UI.
   - Trả về toạ độ và độ tin cậy.

3. **Executor (automation runtime)**
   - Chuyển hành động thành sự kiện chuột/phím.
   - Hỗ trợ retry, timeout, và rollback thao tác đơn giản.

4. **Safety Layer**
   - Danh sách cấm (xoá file, chuyển tiền, gửi email tự động không xác nhận).
   - Yêu cầu xác nhận ở các bước nhạy cảm.
   - Nút “Emergency Stop” luôn hiển thị.

5. **Memory & Logs**
   - Lưu ngữ cảnh phiên làm việc.
   - Ghi log thao tác để debug/audit.

## 3) Công nghệ gợi ý (Python)

- **Điều khiển chuột/phím**: `pyautogui`, `pynput`.
- **Chụp màn hình**: `mss`.
- **OCR/vision**: `pytesseract`, `opencv-python`.
- **LLM orchestration**: OpenAI API / local model qua `ollama`.
- **UI app desktop**: `PySide6` hoặc `Electron` (nếu muốn giao diện đẹp).

> Nếu bạn mới bắt đầu: dùng Python trước để dựng agent nhanh, sau đó tối ưu hiệu năng ở bước 2.

## 4) Luồng xử lý chuẩn

1. User nhập mục tiêu.
2. Agent chụp màn hình + trích xuất trạng thái UI.
3. LLM tạo kế hoạch bước nhỏ.
4. Safety kiểm tra từng bước.
5. Executor chạy 1 bước.
6. Chụp màn hình lại để kiểm tra kết quả.
7. Lặp đến khi hoàn thành hoặc gặp lỗi.

## 5) Pseudocode tối giản

```python
while not done:
    screenshot = capture_screen()
    state = detect_ui_elements(screenshot)

    plan = planner(user_goal, state, history)
    action = plan.next_action()

    if not safety_allow(action):
        ask_user_confirm(action)
        if not user_confirmed:
            break

    result = executor.run(action)
    history.append({"action": action, "result": result})

    if user_pressed_emergency_stop():
        break
```

## 6) Các cơ chế an toàn bắt buộc

- **Emergency stop phím nóng** (ví dụ `Ctrl+Shift+X`).
- **Giới hạn vùng thao tác** (chỉ trong cửa sổ được user chọn).
- **Dry-run mode**: chỉ highlight nơi sẽ click, chưa click thật.
- **Xác nhận 2 lớp** cho hành động nhạy cảm.
- **Rate limit** để tránh spam click/phím.

## 7) Kế hoạch triển khai 14 ngày

- **Ngày 1-2**: dựng khung app + hotkey stop + log.
- **Ngày 3-5**: chụp màn hình + OCR + detect nút đơn giản.
- **Ngày 6-8**: tích hợp planner LLM tạo action JSON.
- **Ngày 9-10**: executor click/type + kiểm tra hậu điều kiện.
- **Ngày 11-12**: safety rules + confirm dialog.
- **Ngày 13-14**: test thực tế 10 task (mở app, nhập form, copy dữ liệu, ...).

## 8) Những lỗi thường gặp

- Lệch toạ độ do scale màn hình (125%, 150%).
- OCR sai do font nhỏ hoặc nền tương phản thấp.
- Pop-up bất ngờ làm planner “mất ngữ cảnh”.
- Agent lặp thao tác vì không kiểm tra hậu điều kiện.

## 9) Mở rộng sau MVP

- Học thói quen người dùng (macro thông minh).
- Agent đa ứng dụng theo workflow (Excel → Chrome → Email).
- Chế độ “tự giải thích” từng bước để dễ kiểm soát.

---

Nếu muốn, bước tiếp theo có thể là tạo luôn một bản **starter code Python** gồm:
- `planner.py`
- `vision.py`
- `executor.py`
- `safety.py`
- `main.py`

để bạn chạy thử ngay trên máy.
