<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bài tập Giao diện Tin tức</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f5f5f5;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .news-card {
            width: 450px;
            background-color: #ffffff;
            border: 1px solid #7c629d;
            border-bottom-right-radius: 30px;
            overflow: hidden;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
        }
        .card-top {
            background-color: #fbf5fa;
            padding: 15px;
        }
        .image-container {
            border: 1px solid #a292ba;
            padding: 2px;
            background-color: #fff;
        }
        .image-container img {
            width: 100%;
            display: block;
            height: auto;
        }
        .card-title {
            color: #4a157d; 
            font-size: 18px;
            font-weight: bold;
            margin-top: 15px;
            margin-bottom: 5px;
            line-height: 1.4;
        }
        .card-bottom {
            background-color: #ffffff;
            padding: 20px 25px 25px 20px;
        }
        .news-list {
            margin: 0;
            padding-left: 20px;
            list-style-type: disc;
        }
        .news-list li {
            color: #2c3e50;
            font-size: 14.5px;
            line-height: 1.5;
            margin-bottom: 12px;
        }
    </style>
</head>
<body>

    <div class="news-card">
        
        <div class="card-top">
            <div class="image-container">
                <img src="hoc-sinh.jpg" alt="Học sinh đi học">
            </div>
            <h2 class="card-title">
                Nghệ An 4/441 bài thi vào lớp 10 thay đổi điểm sau chấm phúc khảo
            </h2>
        </div>

        <div class="card-bottom">
            <ul class="news-list">
                <li>Mốc thời gian thí sinh cần nhớ sau kỳ thi THPT Quốc gia 2019</li>
                <li>Có cần thiết phải chấm lại toàn bộ những bài thi ngữ văn có điểm cao?</li>
                <li>Xử lý như thế nào nếu điểm bài thi Ngữ văn lệch nhau giữa 2 lần chấm?</li>
            </ul>
        </div>

    </div>

</body>
</html>
