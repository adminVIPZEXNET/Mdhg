<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>میکس پلی - Mix Play</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #1a73e8;
            --secondary: #0f9d58;
            --dark: #202124;
            --light: #f8f9fa;
            --accent: #4285f4;
            --text: #3c4043;
            --shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }

        body {
            background: linear-gradient(135deg, #1a73e8 0%, #0f9d58 100%);
            color: var(--text);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            background-color: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: var(--shadow);
            display: flex;
            flex-direction: column;
            min-height: 90vh;
        }

        header {
            background: linear-gradient(to right, var(--primary), var(--secondary));
            color: white;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 24px;
            font-weight: bold;
        }

        .logo i {
            font-size: 30px;
        }

        nav {
            display: flex;
            gap: 20px;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            padding: 8px 15px;
            border-radius: 50px;
            transition: background 0.3s;
        }

        nav a:hover {
            background: rgba(255, 255, 255, 0.2);
        }

        .main-content {
            display: flex;
            flex: 1;
        }

        .sidebar {
            width: 250px;
            background-color: #f1f8ff;
            padding: 20px;
            border-left: 1px solid #e6e6e6;
        }

        .sidebar h3 {
            color: var(--primary);
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--primary);
        }

        .sidebar ul {
            list-style: none;
        }

        .sidebar li {
            margin-bottom: 15px;
        }

        .sidebar a {
            color: var(--text);
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 10px;
            border-radius: 10px;
            transition: all 0.3s;
        }

        .sidebar a:hover {
            background-color: var(--primary);
            color: white;
        }

        .content {
            flex: 1;
            padding: 30px;
            overflow-y: auto;
        }

        .section-title {
            color: var(--primary);
            margin-bottom: 25px;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--secondary);
            font-size: 24px;
        }

        .apps-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 25px;
            margin-bottom: 30px;
        }

        .app-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: transform 0.3s;
        }

        .app-card:hover {
            transform: translateY(-5px);
        }

        .app-image {
            height: 180px;
            background: linear-gradient(to right, var(--primary), var(--secondary));
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            font-size: 50px;
        }

        .app-info {
            padding: 20px;
        }

        .app-title {
            font-size: 18px;
            font-weight: bold;
            margin-bottom: 10px;
            color: var(--dark);
        }

        .app-desc {
            color: #666;
            margin-bottom: 15px;
            font-size: 14px;
        }

        .app-meta {
            display: flex;
            justify-content: space-between;
            color: #888;
            font-size: 13px;
            margin-bottom: 15px;
        }

        .download-btn {
            display: block;
            width: 100%;
            padding: 12px;
            background: linear-gradient(to right, var(--primary), var(--secondary));
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            transition: opacity 0.3s;
        }

        .download-btn:hover {
            opacity: 0.9;
        }

        .auth-forms {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .form-container {
            background: #f9f9f9;
            padding: 25px;
            border-radius: 15px;
            box-shadow: var(--shadow);
        }

        .form-title {
            color: var(--primary);
            margin-bottom: 20px;
            text-align: center;
            font-size: 22px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }

        .form-group input {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 16px;
        }

        .submit-btn {
            background: linear-gradient(to right, var(--primary), var(--secondary));
            color: white;
            border: none;
            padding: 15px;
            border-radius: 8px;
            width: 100%;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: opacity 0.3s;
        }

        .submit-btn:hover {
            opacity: 0.9;
        }

        footer {
            background: var(--dark);
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: auto;
        }

        .admin-panel {
            display: none;
            background: #f1f8ff;
            padding: 20px;
            border-radius: 15px;
            margin-top: 30px;
        }

        .admin-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }

        .admin-table th, .admin-table td {
            padding: 12px 15px;
            text-align: right;
            border-bottom: 1px solid #ddd;
        }

        .admin-table th {
            background-color: var(--primary);
            color: white;
        }

        .action-btn {
            padding: 8px 15px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-left: 5px;
        }

        .accept-btn {
            background-color: var(--secondary);
            color: white;
        }

        .reject-btn {
            background-color: #ea4335;
            color: white;
        }

        @media (max-width: 900px) {
            .auth-forms {
                grid-template-columns: 1fr;
            }
            
            .main-content {
                flex-direction: column;
            }
            
            .sidebar {
                width: 100%;
                border-left: none;
                border-top: 1px solid #e6e6e6;
            }
        }

        @media (max-width: 600px) {
            .apps-grid {
                grid-template-columns: 1fr;
            }
            
            nav {
                flex-wrap: wrap;
                justify-content: center;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="logo">
                <i class="fas fa-play-circle"></i>
                <span>میکس پلی</span>
            </div>
            <nav>
                <a href="#"><i class="fas fa-home"></i> صفحه اصلی</a>
                <a href="#"><i class="fas fa-user"></i> پروفایل</a>
                <a href="#"><i class="fas fa-cog"></i> تنظیمات</a>
                <a href="#" id="admin-link"><i class="fas fa-lock"></i> پنل ادمین</a>
            </nav>
        </header>
        
        <div class="main-content">
            <div class="content">
                <h2 class="section-title">برنامه های منتخب</h2>
                
                <div class="apps-grid">
                    <div class="app-card">
                        <div class="app-image">
                            <i class="fab fa-android"></i>
                        </div>
                        <div class="app-info">
                            <h3 class="app-title">واتساپ مسنجر</h3>
                            <p class="app-desc">برنامه پیام رسان با قابلیت چت و تماس صوتی و تصویری</p>
                            <div class="app-meta">
                                <span>نسخه: 2.22.25</span>
                                <span>65MB</span>
                            </div>
                            <button class="download-btn">دانلود</button>
                        </div>
                    </div>
                    
                    <div class="app-card">
                        <div class="app-image">
                            <i class="fas fa-gamepad"></i>
                        </div>
                        <div class="app-info">
                            <h3 class="app-title">کال آف دیوتی</h3>
                            <p class="app-desc">بازی اکشن آنلاین با گرافیک فوق العاده</p>
                            <div class="app-meta">
                                <span>نسخه: 1.5.38</span>
                                <span>1.2GB</span>
                            </div>
                            <button class="download-btn">دانلود</button>
                        </div>
                    </div>
                    
                    <div class="app-card">
                        <div class="app-image">
                            <i class="fas fa-music"></i>
                        </div>
                        <div class="app-info">
                            <h3 class="app-title">اسپاتیفای</h3>
                            <p class="app-desc">پخش موسیقی و پادکست با میلیون ها آهنگ</p>
                            <div class="app-meta">
                                <span>نسخه: 8.7.50</span>
                                <span>85MB</span>
                            </div>
                            <button class="download-btn">دانلود</button>
                        </div>
                    </div>
                    
                    <div class="app-card">
                        <div class="app-image">
                            <i class="fas fa-video"></i>
                        </div>
                        <div class="app-info">
                            <h3 class="app-title">Netflix</h3>
                            <p class="app-desc">تماشای فیلم و سریال با کیفیت بالا</p>
                            <div class="app-meta">
                                <span>نسخه: 5.12.0</span>
                                <span>78MB</span>
                            </div>
                            <button class="download-btn">دانلود</button>
                        </div>
                    </div>
                </div>
                
                <h2 class="section-title">ثبت نام / ورود</h2>
                
                <div class="auth-forms">
                    <div class="form-container">
                        <h3 class="form-title">ورود به حساب کاربری</h3>
                        <div class="form-group">
                            <label for="login-username">نام کاربری</label>
                            <input type="text" id="login-username" placeholder="نام کاربری خود را وارد کنید">
                        </div>
                        <div class="form-group">
                            <label for="login-password">رمز عبور</label>
                            <input type="password" id="login-password" placeholder="رمز عبور خود را وارد کنید">
                        </div>
                        <button class="submit-btn">ورود</button>
                    </div>
                    
                    <div class="form-container">
                        <h3 class="form-title">ایجاد حساب جدید</h3>
                        <div class="form-group">
                            <label for="register-name">نام</label>
                            <input type="text" id="register-name" placeholder="نام خود را وارد کنید">
                        </div>
                        <div class="form-group">
                            <label for="register-family">نام خانوادگی</label>
                            <input type="text" id="register-family" placeholder="نام خانوادگی خود را وارد کنید">
                        </div>
                        <div class="form-group">
                            <label for="register-email">ایمیل</label>
                            <input type="email" id="register-email" placeholder="ایمیل خود را وارد کنید">
                        </div>
                        <div class="form-group">
                            <label for="register-username">نام کاربری</label>
                            <input type="text" id="register-username" placeholder="نام کاربری مورد نظر را وارد کنید">
                        </div>
                        <div class="form-group">
                            <label for="register-password">رمز عبور</label>
                            <input type="password" id="register-password" placeholder="رمز عبور قوی انتخاب کنید">
                        </div>
                        <button class="submit-btn">ثبت نام</button>
                    </div>
                </div>
                
                <div id="admin-panel" class="admin-panel">
                    <h2 class="section-title">پنل مدیریت</h2>
                    
                    <h3>برنامه های در انتظار تایید</h3>
                    <table class="admin-table">
                        <thead>
                            <tr>
                                <th>نام برنامه</th>
                                <th>ارسال کننده</th>
                                <th>تاریخ ارسال</th>
                                <th>عملیات</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td>Telegram</td>
                                <td>user123</td>
                                <td>1402/05/15</td>
                                <td>
                                    <button class="action-btn accept-btn">تایید</button>
                                    <button class="action-btn reject-btn">رد</button>
                                </td>
                            </tr>
                            <tr>
                                <td>Instagram</td>
                                <td>user456</td>
                                <td>1402/05/16</td>
                                <td>
                                    <button class="action-btn accept-btn">تایید</button>
                                    <button class="action-btn reject-btn">رد</button>
                                </td>
                            </tr>
                            <tr>
                                <td>Adobe Photoshop</td>
                                <td>user789</td>
                                <td>1402/05/17</td>
                                <td>
                                    <button class="action-btn accept-btn">تایید</button>
                                    <button class="action-btn reject-btn">رد</button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            
            <div class="sidebar">
                <h3>دسته بندی برنامه ها</h3>
                <ul>
                    <li><a href="#"><i class="fas fa-gamepad"></i> بازی ها</a></li>
                    <li><a href="#"><i class="fas fa-music"></i> موزیک و صدا</a></li>
                    <li><a href="#"><i class="fas fa-video"></i> ویدیو</a></li>
                    <li><a href="#"><i class="fas fa-paint-brush"></i> طراحی</a></li>
                    <li><a href="#"><i class="fas fa-utensils"></i> غذایی</a></li>
                    <li><a href="#"><i class="fas fa-shopping-cart"></i> خرید</a></li>
                    <li><a href="#"><i class="fas fa-book"></i> آموزشی</a></li>
                    <li><a href="#"><i class="fas fa-wrench"></i> ابزارها</a></li>
                </ul>
                
                <h3>برنامه های پرطرفدار</h3>
                <ul>
                    <li><a href="#"><i class="fab fa-whatsapp"></i> واتساپ</a></li>
                    <li><a href="#"><i class="fab fa-instagram"></i> اینستاگرام</a></li>
                    <li><a href="#"><i class="fab fa-telegram"></i> تلگرام</a></li>
                    <li><a href="#"><i class="fas fa-shield-alt"></i> آنتی ویروس</a></li>
                </ul>
            </div>
        </div>
        
        <footer>
            <p>کلیه حقوق برای میکس پلی محفوظ است © ۱۴۰۲</p>
        </footer>
    </div>

    <script>
        // مدیریت نمایش پنل ادمین
        document.getElementById('admin-link').addEventListener('click', function(e) {
            e.preventDefault();
            const adminPanel = document.getElementById('admin-panel');
            if (adminPanel.style.display === 'block') {
                adminPanel.style.display = 'none';
            } else {
                adminPanel.style.display = 'block';
            }
        });

        // شبیه سازی فرآیند لاگین
        document.querySelector('.submit-btn').addEventListener('click', function() {
            const username = document.getElementById('login-username').value;
            const password = document.getElementById('login-password').value;
            
            if (username === 'admin' && password === 'admin') {
                alert('خوش آمدید ادمین عزیز!');
                document.getElementById('admin-panel').style.display = 'block';
            } else if (username && password) {
                alert('ورود موفقیت آمیز بود!');
            } else {
                alert('لطفا نام کاربری و رمز عبور را وارد کنید.');
            }
        });

        // شبیه سازی فرآیند ثبت نام
        document.querySelectorAll('.submit-btn')[1].addEventListener('click', function() {
            const name = document.getElementById('register-name').value;
            const family = document.getElementById('register-family').value;
            const email = document.getElementById('register-email').value;
            const username = document.getElementById('register-username').value;
            const password = document.getElementById('register-password').value;
            
            if (name && family && email && username && password) {
                alert('ثبت نام با موفقیت انجام شد!');
            } else {
                alert('لطفا تمام فیلدها را پر کنید.');
            }
        });

        // شبیه سازی دکمه های دانلود
        document.querySelectorAll('.download-btn').forEach(btn => {
            btn.addEventListener('click', function() {
                alert('دانلود برنامه آغاز شد!');
            });
        });

        // شبیه سازی دکمه های تایید و رد در پنل ادمین
        document.querySelectorAll('.accept-btn').forEach(btn => {
            btn.addEventListener('click', function() {
                alert('برنامه با موفقیت تایید شد!');
            });
        });

        document.querySelectorAll('.reject-btn').forEach(btn => {
            btn.addEventListener('click', function() {
                alert('برنامه رد شد!');
            });
        });
    </script>
</body>
</html>
