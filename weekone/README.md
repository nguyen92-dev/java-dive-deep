Tuần 1: JVM Architecture & ClassLoader

Mục tiêu: Hiểu code được load vào RAM như thế nào. Không dùng new theo cách thông thường.

    Lý thuyết cần đọc: ClassLoader Delegation Hierarchy (Bootstrap -> Extension/Platform -> Application).

    Bài tập 1: Viết Custom ClassLoader

        Yêu cầu: Tạo một file .class (ví dụ SecretService.class), mã hóa nó (đổi từng byte +1 chẳng hạn).

        Code: Viết một chương trình Java main, dùng CustomClassLoader để đọc file mã hóa đó, giải mã (trừ byte -1) và load vào JVM, sau đó dùng Reflection để gọi hàm.

        Câu hỏi cần trả lời: Tại sao 2 class giống hệt nhau, load bằng 2 ClassLoader khác nhau lại không thể ép kiểu (cast) sang nhau?
