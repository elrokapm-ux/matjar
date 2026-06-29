<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>المتجر المصري - لخدمات السوشيال ميديا</title>
    <style>
        :root {
            --primary-color: #00f2fe;
            --secondary-color: #4facfe;
            --bg-color: #0b0f19;
            --card-bg: #1a233a;
            --text-color: #ffffff;
            --accent-color: #ff4a5a;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 20px;
            text-align: center;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        header {
            margin-bottom: 30px;
            padding: 30px 20px;
            background: linear-gradient(135deg, #1e3c72, #2a5298);
            border-radius: 15px;
            box-shadow: 0 4px 15px rgba(42, 82, 152, 0.4);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        header h1 {
            margin: 0;
            font-size: 2.8rem;
            color: #fff;
            text-shadow: 0 2px 4px rgba(0,0,0,0.3);
        }

        header p {
            margin: 12px 0 0;
            font-size: 1.2rem;
            color: var(--primary-color);
            font-weight: bold;
        }

        /* روابط التواصل العلوية */
        .top-links {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 25px;
            flex-wrap: wrap;
        }

        .top-btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 12px 24px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1rem;
            transition: transform 0.2s, box-shadow 0.2s;
            color: #fff;
        }

        .btn-facebook {
            background: #1877f2;
            box-shadow: 0 4px 12px rgba(24, 119, 242, 0.3);
        }

        .btn-whatsapp {
            background: #25d366;
            box-shadow: 0 4px 12px rgba(37, 211, 102, 0.3);
        }

        .top-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 15px rgba(255,255,255,0.1);
        }

        .payment-alert {
            background: linear-gradient(135deg, #7a1515, #b71c1c);
            border: 2px solid var(--accent-color);
            padding: 20px;
            border-radius: 12px;
            margin-bottom: 40px;
            text-align: center;
            font-weight: bold;
            color: #ffffff;
            font-size: 1.15rem;
            box-shadow: 0 6px 12px rgba(0,0,0,0.4);
            line-height: 1.6;
        }

        .payment-alert span {
            color: #fffb00;
            font-size: 1.3rem;
            display: block;
            margin-top: 5px;
        }

        .section-title {
            font-size: 1.8rem;
            margin: 40px 0 20px;
            color: var(--primary-color);
            border-bottom: 2px solid var(--card-bg);
            padding-bottom: 10px;
            text-align: right;
            padding-right: 10px;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-bottom: 20px;
        }

        .card {
            background-color: var(--card-bg);
            border-radius: 12px;
            padding: 22px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            border: 1px solid rgba(255,255,255,0.05);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0, 242, 254, 0.25);
        }

        .card h3 {
            margin-top: 0;
            color: #fff;
            font-size: 1.35rem;
            line-height: 1.4;
        }

        .price {
            font-size: 1.8rem;
            font-weight: bold;
            color: #00ffcc;
            margin: 15px 0 5px;
        }

        .note {
            font-size: 0.95rem;
            color: #a0aec0;
            margin-bottom: 18px;
        }

        .order-btn {
            background: linear-gradient(135deg, var(--secondary-color), var(--primary-color));
            color: #0b0f19;
            border: none;
            padding: 12px 20px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            font-size: 1rem;
            transition: opacity 0.2s;
        }

        .order-btn:hover {
            opacity: 0.9;
        }

        /* Form Style */
        .order-form-section {
            background-color: var(--card-bg);
            padding: 35px;
            border-radius: 15px;
            max-width: 650px;
            margin: 50px auto;
            box-shadow: 0 6px 15px rgba(0,0,0,0.4);
            text-align: right;
            border: 1px solid rgba(255,255,255,0.08);
        }

        .order-form-section h2 {
            text-align: center;
            color: var(--primary-color);
            margin-top: 0;
            font-size: 1.8rem;
            margin-bottom: 25px;
        }

        .form-group {
            margin-bottom: 22px;
        }

        .form-group label {
            display: block;
            margin-bottom: 10px;
            font-weight: bold;
            font-size: 1.05rem;
        }

        .form-group input, .form-group select {
            width: 100%;
            padding: 14px;
            border-radius: 8px;
            border: 1px solid #2d3748;
            background-color: #0b0f19;
            color: #fff;
            box-sizing: border-box;
            font-size: 1rem;
        }

        .form-group input:focus, .form-group select:focus {
            outline: none;
            border-color: var(--primary-color);
            box-shadow: 0 0 5px rgba(0, 242, 254, 0.5);
        }

        .file-instruction {
            display: block;
            margin-top: 8px;
            font-size: 0.9rem;
            color: #ffb700;
            font-weight: bold;
        }

        .submit-btn {
            width: 100%;
            background: linear-gradient(135deg, #25d366, #128c7e);
            color: white;
            border: none;
            padding: 16px;
            border-radius: 8px;
            font-size: 1.15rem;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.2s;
            box-shadow: 0 4px 10px rgba(37, 211, 102, 0.3);
        }

        .submit-btn:hover {
            transform: scale(1.01);
        }

        footer {
            margin-top: 60px;
            color: #718096;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <h1>المتجر المصري</h1>
            <p>المنصة الرائدة لتزويد متابعين وتفاعلات السوشيال ميديا</p>
        </header>

        <div class="top-links">
            <a href="https://www.facebook.com/share/18jdKFgS8f/" target="_blank" class="top-btn btn-facebook">
                <span>صفحتنا على فيسبوك</span>
            </a>
            <a href="https://chat.whatsapp.com/IETN5Hgx68LGDiGpeghfP7" target="_blank" class="top-btn btn-whatsapp">
                <span>جروب الواتساب الخاص بنا</span>
            </a>
        </div>

        <div class="payment-alert">
            🚨 تنبيه هام جداً قبل طلب أي خدمة: <br>
            يجب أولاً تحويل قيمة الخدمة فودافون كاش على الرقم التالي: 
            <span>01278863200</span>
            ⚠️ لن يتم البدء في تنفيذ أي عملية أو معالجة الطلب إلا بعد تحويل الفلوس وإرسال صورة (إسكرين شوت) للتحويل إلى نفس الرقم عبر الواتساب!
        </div>

        <div class="section-title">خدمات تيك توك (TikTok)</div>
        <div class="services-grid">
            <div class="card">
                <h3>1000 متابع تيك توك (نشطين)</h3>
                <div class="price">250 ج</div>
                <div class="note">الوصول والسرعة خلال 112 ساعة</div>
                <button class="order-btn" onclick="selectService('1000 متابع تيك توك نشطين (250ج)', 'page')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 متابع تيك توك</h3>
                <div class="price">150 ج</div>
                <div class="note">زيادة سريعة وممتازة للأرقام</div>
                <button class="order-btn" onclick="selectService('1000 متابع تيك توك (150ج)', 'page')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 لايك تيك توك</h3>
                <div class="price">15 ج</div>
                <div class="note">رفع تفاعل المنشورات والفيديوهات</div>
                <button class="order-btn" onclick="selectService('1000 لايك تيك توك (15ج)', 'video')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 لايك لتعليق تيك توك</h3>
                <div class="price">15 ج</div>
                <div class="note">زيادة لايكات الكومنت الخاص بك وتصعيده</div>
                <button class="order-btn" onclick="selectService('1000 لايك تعليق تيك توك (15ج)', 'video')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 حفظ تيك توك</h3>
                <div class="price">15 ج</div>
                <div class="note">رفع الفيديوهات في خوارزميات التيك توك وتفضيلها</div>
                <button class="order-btn" onclick="selectService('1000 حفظ تيك توك (15ج)', 'video')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 مشاركة (شير) تيك توك</h3>
                <div class="price">7 ج</div>
                <div class="note">زيادة انتشار الفيديو وحركة الإكسبلور</div>
                <button class="order-btn" onclick="selectService('1000 مشاركة تيك توك (7ج)', 'video')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 مشاهدة تيك توك</h3>
                <div class="price">5 ج</div>
                <div class="note">أرخص وأسرع مشاهدات للحساب</div>
                <button class="order-btn" onclick="selectService('1000 مشاهدة تيك توك (5ج)', 'video')">طلب الخدمة</button>
            </div>
        </div>

        <div class="section-title">خدمات إنستغرام (Instagram)</div>
        <div class="services-grid">
            <div class="card">
                <h3>1000 متابع إنستغرام (VIP)</h3>
                <div class="price">40 ج</div>
                <div class="note">حسابات ممتازة بجودة عالية للبروفايل</div>
                <button class="order-btn" onclick="selectService('1000 متابع انستا (40ج)', 'page')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 متابع إنستغرام (عادي)</h3>
                <div class="price">30 ج</div>
                <div class="note">ثبات وسرعة جيدة في التنفيذ</div>
                <button class="order-btn" onclick="selectService('1000 متابع انستا (30ج)', 'page')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 متابع إنستغرام (بدون ضمان)</h3>
                <div class="price">20 ج</div>
                <div class="note">سعر اقتصادي جداً ومناسب للجميع</div>
                <button class="order-btn" onclick="selectService('1000 متابع انستا بدون ضمان (20ج)', 'page')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 لايك إنستغرام</h3>
                <div class="price">10 ج</div>
                <div class="note">تفاعل ممتاز على الصور والفيديوهات</div>
                <button class="order-btn" onclick="selectService('1000 لايك انستا (10ج)', 'video')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 لايك إنستغرام (بدون ضمان)</h3>
                <div class="price">10 ج</div>
                <div class="note">أرخص سعر لايكات على الإطلاق</div>
                <button class="order-btn" onclick="selectService('1000 لايك انستا بدون ضمان (10ج)', 'video')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 مشاهدة منشور إنستغرام</h3>
                <div class="price">5 ج</div>
                <div class="note">زيادة فورية لمشاهدات بوست أو فيديو انستا</div>
                <button class="order-btn" onclick="selectService('1000 مشاهدة منشور انستجرام (5ج)', 'video')">طلب الخدمة</button>
            </div>
        </div>

        <div class="section-title">خدمات فيسبوك (Facebook)</div>
        <div class="services-grid">
            <div class="card">
                <h3>إعلان ممول فيسبوك (باقة الـ 650 ساعة)</h3>
                <div class="price">700 ج</div>
                <div class="note">باقة إعلانية مخصصة وممولة لرفع انتشار صفحتك</div>
                <button class="order-btn" onclick="selectService('إعلان ممول فيسبوك باقة 650 ساعة (700ج)', 'page')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 متابع فيسبوك</h3>
                <div class="price">30 ج</div>
                <div class="note">تزويد بروفايل أو صفحات عامة</div>
                <button class="order-btn" onclick="selectService('1000 متابع فيس بوك (30ج)', 'page')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 ريأكت فيسبوك</h3>
                <div class="price">25 ج</div>
                <div class="note">تفاعل منوع (لايك، إعجاب، واو، إلخ)</div>
                <button class="order-btn" onclick="selectService('1000 ريأكت فيس بوك (25ج)', 'video')">طلب الخدمة</button>
            </div>
            <div class="card">
                <h3>1000 مشاهدة فيديو أو ريلز فيسبوك</h3>
                <div class="price">7 ج</div>
                <div class="note">زيادة المشاهدات على الفيديوهات والمقاطع القصيرة</div>
                <button class="order-btn" onclick="selectService('1000 مشاهدة فيسبوك فيديو او ريلز (7ج)', 'video')">طلب الخدمة</button>
            </div>
        </div>

        <div class="order-form-section" id="order-form-block">
            <h2>استمارة تأكيد وإرسال الطلب</h2>
            <form onsubmit="handleSubmit(event)">
                <div class="form-group">
                    <label for="service-select">اختر الخدمة التي قمت بالدفع لها:</label>
                    <select id="service-select" onchange="updateLinkFields()" required>
                        <option value="" disabled selected>اختر الخدمة من هنا أو اضغط "طلب الخدمة" بالأعلى</option>
                        <option value="page">1000 متابع تيك توك نشطين (250ج) - يوصل خلال 112 ساعة</option>
                        <option value="page">1000 متابع تيك توك (150ج)</option>
                        <option value="video">1000 لايك تيك توك (15ج)</option>
                        <option value="video">1000 لايك تعليق تيك توك (15ج)</option>
                        <option value="video">1000 حفظ تيك توك (15ج)</option>
                        <option value="video">1000 مشاركة تيك توك (7ج)</option>
                        <option value="video">1000 مشاهدة تيك توك (5ج)</option>
                        <option value="page">1000 متابع انستا (40ج)</option>
                        <option value="page">1000 متابع انستا (30ج)</option>
                        <option value="page">1000 متابع انستا بدون ضمان (20ج)</option>
                        <option value="video">1000 لايك انستا (10ج)</option>
                        <option value="video">1000 لايك انستا بدون ضمان (10ج)</option>
                        <option value="video">1000 مشاهدة منشور انستجرام (5ج)</option>
                        <option value="page">إعلان ممول فيسبوك باقة 650 ساعة (700ج)</option>
                        <option value="page">1000 متابع فيس بوك (30ج)</option>
                        <option value="video">1000 ريأكت فيس بوك (25ج)</option>
                        <option value="video">1000 مشاهدة فيسبوك فيديو او ريلز (7ج)</option>
                    </select>
                </div>

                <div class="form-group">
                    <label for="user-name">اسمك الثنائي أو رقم التواصل:</label>
                    <input type="text" id="user-name" placeholder="اكتب اسمك أو رقم الواتساب الخاص بك" required>
                </div>

                <div class="form-group" id="link-group">
                    <label id="link-label" for="link-input">رابط الطلب:</label>
                    <input type="url" id="link-input" placeholder="ضع الرابط الصحيح هنا" required>
                </div>

                <div class="form-group">
                    <label for="payment-number">الرقم الذي قمت بالتحويل منه ومبلغ التحويل:</label>
                    <input type="text" id="payment-number" placeholder="مثال: تم التحويل من رقم 012xxxxxxx" required>
                    <span class="file-instruction">⚠️ تذكر: ستحتاج لإرسال صورة الإسكرين شوت عبر المحادثة في الخطوة القادمة لتأكيد طلبك.</span>
                </div>

                <button type="submit" class="submit-btn">إرسال الطلب وإرفاق الإسكرين على الواتساب</button>
            </form>
        </div>
    </div>

    <footer>
        <p>جميع الحقوق محفوظة &copy; المتجر المصري 2026</p>
    </footer>

    <script>
        function selectService(serviceName, type) {
            const selectEl = document.getElementById('service-select');
            
            for (let i = 0; i < selectEl.options.length; i++) {
                if (selectEl.options[i].text.includes(serviceName) || serviceName.includes(selectEl.options[i].text.substring(0,15))) {
                    selectEl.selectedIndex = i;
                    break;
                }
            }
            
            updateLinkFields();
            document.getElementById('order-form-block').scrollIntoView({ behavior: 'smooth' });
        }

        function updateLinkFields() {
            const selectEl = document.getElementById('service-select');
            const selectedOption = selectEl.options[selectEl.selectedIndex];
            const type = selectedOption.value;
            
            const label = document.getElementById('link-label');
            const input = document.getElementById('link-input');

            if (type === 'page') {
                label.innerText = 'لينك الصفحة الشخصية (الحساب المراد تزويده):';
                input.placeholder = 'ضع هنا رابط حساب التيك توك أو الانستا أو الفيس بوك';
            } else if (type === 'video') {
                label.innerText = 'لينك الفيديو أو المنشور المُراد دعمه:';
                input.placeholder = 'ضع هنا رابط الفيديو أو الريل المُراد تزويده باللايكات/المشاهدات';
            }
        }

        document.getElementById('service-select').addEventListener('change', updateLinkFields);

        function handleSubmit(event) {
            event.preventDefault();
            
            const service = document.getElementById('service-select').options[document.getElementById('service-select').selectedIndex].text;
            const name = document.getElementById('user-name').value;
            const link = document.getElementById('link-input').value;
            const paymentNum = document.getElementById('payment-number').value;
            
            const message = `🇪🇬 طلب جديد من [المتجر المصري]\n\n` +
                            `✨ *الخدمة المطلوبة:* ${service}\n` +
                            `👤 *اسم العميل:* ${name}\n` +
                            `🔗 *الرابط المرسل:* ${link}\n` +
                            `📱 *بيانات التحويل:* ${paymentNum}\n\n` +
                            `🖼️ (مرفق لكم في الرسالة التالية صورة الإسكرين شوت لتأكيد عملية التحويل للرقم 01278863200)`;
            
            const whatsappNumber = "201278863200"; 
            const encodedMessage = encodeURIComponent(message);
            
            window.open(`https://wa.me/${whatsappNumber}?text=${encodedMessage}`, '_blank');
        }
    </script>
</body>
</html>
