# [Dự đoán điểm đánh giá IMDB và phân cụm phim]

Dự đoán điểm đánh giá IMDB và phân cụm phim

## Mục lục

- [Yêu cầu cài đặt](#yêu-cầu-cài-đặt)
- [Hướng dẫn cài đặt](#hướng-dẫn-cài-đặt)
- [Cách chạy Notebook](#cách-chạy-notebook)

## Yêu cầu cài đặt

Để chạy notebook này, bạn cần cài đặt các phần mềm và thư viện sau:

- **Python**: Phiên bản 3.10,0. Bạn có thể tải Python tại [python.org](https://www.python.org/).
- **Jupyter Notebook hoặc JupyterLab**: Môi trường để chạy file `.ipynb`.
- **Các thư viện Python cần thiết**: Được liệt kê trong file `requirements.txt`.

## Hướng dẫn cài đặt

1.  **(Khuyến nghị) Tạo môi trường ảo:**
    Để tránh xung đột thư viện giữa các dự án, bạn nên tạo một môi trường ảo:
    ```bash
    python -m venv venv
    ```
    Kích hoạt môi trường ảo:
    -   Trên macOS/Linux:
        ```bash
        source venv/bin/activate
        ```
    -   Trên Windows:
        ```bash
        .\venv\Scripts\activate
        ```
    Bạn sẽ thấy `(venv)` xuất hiện ở đầu dòng lệnh nếu kích hoạt thành công.

2.  **Cài đặt các thư viện cần thiết:**
    Cài đặt Jupyter và các thư viện được liệt kê trong `requirements.txt` bằng pip:
    ```bash
    pip install -r requirements.txt
    ```
    *Lưu ý:* Đảm bảo bạn đã kích hoạt môi trường ảo (nếu có) trước khi chạy lệnh `pip install`.

## Cách chạy Notebook

1.  **Khởi động Jupyter:**
    Mở Terminal (hoặc Command Prompt/PowerShell trên Windows), điều hướng đến thư mục chứa file notebook (`.ipynb`) của bạn và chạy lệnh sau:
    ```bash
    jupyter notebook
    ```
    Hoặc nếu bạn muốn sử dụng JupyterLab:
    ```bash
    jupyter lab
    ```
    Lệnh này sẽ khởi động một server Jupyter cục bộ và tự động mở giao diện Jupyter trong trình duyệt web mặc định của bạn.

2.  **Mở file Notebook:**
    Trong giao diện Jupyter trên trình duyệt, bạn sẽ thấy cây thư mục của dự án. Truy cập thư mục "crawl data" và chạy lần lượt các notebook: "cdata.ipynb", "cdata (1).ipynb", "cdata (2).ipynb". Từ đó, thu được các file dữ liệu: "imdb_movies.csv", "imdb_movies (1).csv", "imdb_movies (2).csv".

    Sau khi thu được các file dữ liệu như trên, mở notebook "EDA_FE_ML.ipynb" và tiến hành chạy các cell.

3.  **Chạy các cell:**
    Bên trong notebook, bạn có thể chạy từng cell mã nguồn hoặc văn bản, phía trên các cell có mô tả chức năng của cell:
    -   Chọn một cell và nhấn `Shift + Enter` để chạy cell đó và di chuyển đến cell tiếp theo.
    -   Chọn một cell và nhấn `Ctrl + Enter` (hoặc `Cmd + Enter` trên Mac) để chạy cell đó tại chỗ.
    -   Sử dụng menu `Cell` -> `Run All` để chạy tất cả các cell trong notebook từ đầu đến cuối.

4.  **Dừng Jupyter Server:**
    Khi bạn đã làm việc xong, quay lại cửa sổ Terminal/Command Prompt nơi bạn đã khởi động Jupyter và nhấn `Ctrl + C` hai lần để tắt server.

