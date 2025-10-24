# chitai
<!DOCTYPE html>
<html lang="zh">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>泰国手工艺品 - Thai Crafts</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- 自定义样式 -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@300;400;500;700&family=Noto+Sans+Thai:wght@300;400;500;700&display=swap');
        
        :root {
            --primary-color: #0A2463;
            --secondary-color: #E6AF2E;
            --accent-color: #BF1A2F;
            --light-color: #F8F9FA;
            --dark-color: #343A40;
        }
        
        body {
            font-family: 'Noto Sans SC', 'Noto Sans Thai', sans-serif;
            scroll-behavior: smooth;
        }
        
        .font-thai {
            font-family: 'Noto Sans Thai', sans-serif;
        }
        
        .font-chinese {
            font-family: 'Noto Sans SC', sans-serif;
        }
        
        .hero-section {
            background: linear-gradient(rgba(10, 36, 99, 0.8), rgba(10, 36, 99, 0.8)), url('https://p3-doubao-search-sign.byteimg.com/labis/e68a338f7e8a45f3c4d395a1ff28eadf~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=6CsH%2Bgkk1lo1fA5zR%2Fkop4oNEC8%3D');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
        }
        
        .product-card {
            transition: all 0.3s ease;
        }
        
        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }
        
        .product-image {
            transition: all 0.5s ease;
        }
        
        .product-card:hover .product-image {
            transform: scale(1.05);
        }
        
        .cart-item {
            transition: all 0.3s ease;
        }
        
        .cart-item:hover {
            background-color: rgba(230, 175, 46, 0.1);
        }
        
        .btn-primary {
            background-color: var(--primary-color);
            color: white;
            transition: all 0.3s ease;
        }
        
        .btn-primary:hover {
            background-color: #051a4e;
            transform: translateY(-2px);
        }
        
        .btn-secondary {
            background-color: var(--secondary-color);
            color: var(--dark-color);
            transition: all 0.3s ease;
        }
        
        .btn-secondary:hover {
            background-color: #d49a20;
            transform: translateY(-2px);
        }
        
        .btn-accent {
            background-color: var(--accent-color);
            color: white;
            transition: all 0.3s ease;
        }
        
        .btn-accent:hover {
            background-color: #a01527;
            transform: translateY(-2px);
        }
        
        .category-btn.active {
            background-color: var(--primary-color);
            color: white;
        }
        
        /* 加载动画 */
        .loader {
            border: 5px solid #f3f3f3;
            border-top: 5px solid var(--primary-color);
            border-radius: 50%;
            width: 50px;
            height: 50px;
            animation: spin 1s linear infinite;
            margin: 20px auto;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        /* 淡入动画 */
        .fade-in {
            animation: fadeIn 0.5s ease-in;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        /* 购物车动画 */
        @keyframes cartBounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-5px); }
        }
        
        .cart-bounce {
            animation: cartBounce 0.5s ease;
        }
        
        /* 响应式调整 */
        @media (max-width: 768px) {
            .hero-content h1 {
                font-size: 2rem;
            }
            
            .category-btn {
                margin-bottom: 0.5rem;
            }
        }
    </style>
</head>
<body class="bg-gray-50">
    <!-- 导航栏 -->
    <nav class="bg-white shadow-md sticky top-0 z-50">
        <div class="container mx-auto px-4 py-3">
            <div class="flex justify-between items-center">
                <!-- Logo -->
                <div class="flex items-center">
                    <a href="#" class="flex items-center" onclick="showPage('home-page')">
                        <img src="https://p3-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/71b75c301c4e42888ebf9c99bd30170a~tplv-a9rns2rl98-image.image?rcl=202510241552353F9BAC45AC21545C359B&rk3s=8e244e95&rrcfp=f06b921b&x-expires=1763884385&x-signature=YDDkUgEkI%2Bj%2BP17GTeXDZmMwjjY%3D" alt="泰国手工艺品" class="h-12 w-12">
                        <div class="ml-3">
                            <h1 class="text-xl font-bold text-[#0A2463] chinese-text">泰国手工艺品</h1>
                            <h1 class="text-xl font-bold text-[#0A2463] thai-text hidden">งานชิ้นงานฝีมือไทย</h1>
                        </div>
                    </a>
                </div>
                
                <!-- 语言切换 -->
                <div class="flex items-center space-x-4">
                    <button id="chinese-btn" class="px-3 py-1 rounded-md bg-[#0A2463] text-white font-medium">中文</button>
                    <button id="thai-btn" class="px-3 py-1 rounded-md bg-gray-200 text-gray-700 font-medium">ไทย</button>
                    
                    <!-- 搜索框 -->
                    <div class="hidden md:flex items-center">
                        <input type="text" placeholder="搜索商品..." class="pl-8 pr-4 py-2 rounded-full border border-gray-300 focus:outline-none focus:ring-2 focus:ring-[#0A2463] chinese-placeholder" placeholder-chinese="搜索商品...">
                        <input type="text" placeholder="ค้นหาสินค้า..." class="pl-8 pr-4 py-2 rounded-full border border-gray-300 focus:outline-none focus:ring-2 focus:ring-[#0A2463] thai-placeholder hidden" placeholder-thai="ค้นหาสินค้า...">
                        <i class="fas fa-search absolute ml-3 text-gray-400"></i>
                    </div>
                    
                    <!-- 购物车 -->
                    <div class="relative">
                        <button id="cart-btn" class="p-2 rounded-full hover:bg-gray-100" onclick="showPage('cart-page')">
                            <i class="fas fa-shopping-cart text-[#0A2463] text-xl"></i>
                            <span id="cart-count" class="absolute -top-1 -right-1 bg-[#BF1A2F] text-white text-xs rounded-full h-5 w-5 flex items-center justify-center">0</span>
                        </button>
                    </div>
                    
                    <!-- 移动端菜单按钮 -->
                    <button id="mobile-menu-btn" class="md:hidden p-2 rounded-md hover:bg-gray-100">
                        <i class="fas fa-bars text-[#0A2463] text-xl"></i>
                    </button>
                </div>
            </div>
            
            <!-- 移动端菜单 -->
            <div id="mobile-menu" class="md:hidden hidden mt-4 pb-4">
                <div class="flex items-center mb-4">
                    <input type="text" placeholder="搜索商品..." class="w-full pl-8 pr-4 py-2 rounded-full border border-gray-300 focus:outline-none focus:ring-2 focus:ring-[#0A2463] chinese-placeholder" placeholder-chinese="搜索商品...">
                    <input type="text" placeholder="ค้นหาสินค้า..." class="w-full pl-8 pr-4 py-2 rounded-full border border-gray-300 focus:outline-none focus:ring-2 focus:ring-[#0A2463] thai-placeholder hidden" placeholder-thai="ค้นหาสินค้า...">
                    <i class="fas fa-search absolute ml-3 text-gray-400"></i>
                </div>
                <div class="flex flex-col space-y-2">
                    <button class="px-4 py-2 rounded-md hover:bg-gray-100 chinese-text" onclick="showPage('home-page')">首页</button>
                    <button class="px-4 py-2 rounded-md hover:bg-gray-100 thai-text hidden" onclick="showPage('home-page')">หน้าแรก</button>
                    <button class="px-4 py-2 rounded-md hover:bg-gray-100 chinese-text" onclick="showPage('products-page')">商品列表</button>
                    <button class="px-4 py-2 rounded-md hover:bg-gray-100 thai-text hidden" onclick="showPage('products-page')">รายการสินค้า</button>
                    <button class="px-4 py-2 rounded-md hover:bg-gray-100 chinese-text" onclick="showPage('about-page')">关于我们</button>
                    <button class="px-4 py-2 rounded-md hover:bg-gray-100 thai-text hidden" onclick="showPage('about-page')">เกี่ยวกับเรา</button>
                </div>
            </div>
            
            <!-- 桌面端导航菜单 -->
            <div class="hidden md:flex items-center justify-center mt-4 pb-2">
                <button class="px-6 py-2 rounded-md hover:bg-gray-100 chinese-text" onclick="showPage('home-page')">首页</button>
                <button class="px-6 py-2 rounded-md hover:bg-gray-100 thai-text hidden" onclick="showPage('home-page')">หน้าแรก</button>
                <button class="px-6 py-2 rounded-md hover:bg-gray-100 chinese-text" onclick="showPage('products-page')">商品列表</button>
                <button class="px-6 py-2 rounded-md hover:bg-gray-100 thai-text hidden" onclick="showPage('products-page')">รายการสินค้า</button>
                <button class="px-6 py-2 rounded-md hover:bg-gray-100 chinese-text" onclick="showPage('about-page')">关于我们</button>
                <button class="px-6 py-2 rounded-md hover:bg-gray-100 thai-text hidden" onclick="showPage('about-page')">เกี่ยวกับเรา</button>
            </div>
        </div>
    </nav>

    <!-- 主页 -->
    <div id="home-page" class="page active">
        <!-- 英雄区域 -->
        <section class="hero-section h-[500px] flex items-center justify-center text-white">
            <div class="container mx-auto px-4 text-center">
                <h1 class="text-4xl md:text-5xl font-bold mb-6 chinese-text">探索泰国传统手工艺品</h1>
                <h1 class="text-4xl md:text-5xl font-bold mb-6 thai-text hidden">สำรวจงานชิ้นงานฝีมือไทยดั้งเดิม</h1>
                <p class="text-xl md:text-2xl mb-8 max-w-2xl mx-auto chinese-text">发现独特的泰国文化瑰宝，每一件作品都讲述着古老的故事</p>
                <p class="text-xl md:text-2xl mb-8 max-w-2xl mx-auto thai-text hidden">ค้นพบกิลด์วัฒนธรรมไทยที่เป็นเอกลักษณ์ แต่ละชิ้นงานเล่าเรื่องราวโบราณ</p>
                <button class="bg-[#E6AF2E] hover:bg-[#d49a20] text-[#343A40] font-bold py-3 px-8 rounded-full text-lg transition duration-300 ease-in-out transform hover:-translate-y-1 chinese-text" onclick="showPage('products-page')">立即购买</button>
                <button class="bg-[#E6AF2E] hover:bg-[#d49a20] text-[#343A40] font-bold py-3 px-8 rounded-full text-lg transition duration-300 ease-in-out transform hover:-translate-y-1 thai-text hidden" onclick="showPage('products-page')">ซื้อเลย</button>
            </div>
        </section>
        
        <!-- 特色分类 -->
        <section class="py-16 bg-white">
            <div class="container mx-auto px-4">
                <h2 class="text-3xl font-bold text-center mb-12 chinese-text">特色分类</h2>
                <h2 class="text-3xl font-bold text-center mb-12 thai-text hidden">หมวดหมู่พิเศษ</h2>
                
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <!-- 木雕分类 -->
                    <div class="category-card bg-gray-50 rounded-xl overflow-hidden shadow-lg hover:shadow-xl transition duration-300">
                        <div class="h-64 overflow-hidden">
                            <img src="https://p3-doubao-search-sign.byteimg.com/labis/967459c646e3f56e59079ccf145e2457~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=ka9XI7uciMBNroW3%2BxtHAE2feik%3D" alt="木雕" class="w-full h-full object-cover transition duration-500 hover:scale-110">
                        </div>
                        <div class="p-6">
                            <h3 class="text-xl font-bold mb-2 chinese-text">木雕艺术</h3>
                            <h3 class="text-xl font-bold mb-2 thai-text hidden">ศิลปะไม้แกะสลัก</h3>
                            <p class="text-gray-600 mb-4 chinese-text">精美的泰国木雕作品，展现传统工艺的精湛技艺</p>
                            <p class="text-gray-600 mb-4 thai-text hidden">งานชิ้นงานไม้แกะสลักไทยที่สวยงาม แสดงฝีมือฝีมืออาชีพดั้งเดิม</p>
                            <button class="btn-primary py-2 px-4 rounded-md w-full chinese-text" onclick="filterProducts('woodcarving')">浏览商品</button>
                            <button class="btn-primary py-2 px-4 rounded-md w-full thai-text hidden" onclick="filterProducts('woodcarving')">ดูสินค้า</button>
                        </div>
                    </div>
                    
                    <!-- 陶瓷分类 -->
                    <div class="category-card bg-gray-50 rounded-xl overflow-hidden shadow-lg hover:shadow-xl transition duration-300">
                        <div class="h-64 overflow-hidden">
                            <img src="https://p3-doubao-search-sign.byteimg.com/tos-cn-i-be4g95zd3a/960050681162629150~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=f3ueHJlu5H3KWa6k56nqKSbrv84%3D" alt="陶瓷" class="w-full h-full object-cover transition duration-500 hover:scale-110">
                        </div>
                        <div class="p-6">
                            <h3 class="text-xl font-bold mb-2 chinese-text">陶瓷工艺</h3>
                            <h3 class="text-xl font-bold mb-2 thai-text hidden">ศิลปะเครื่องปอกใบไม้</h3>
                            <p class="text-gray-600 mb-4 chinese-text">传统泰国陶瓷，色彩斑斓，造型独特</p>
                            <p class="text-gray-600 mb-4 thai-text hidden">เครื่องปอกใบไม้ไทยดั้งเดิม สีสันสดใส รูปแบบเอกลักษณ์</p>
                            <button class="btn-primary py-2 px-4 rounded-md w-full chinese-text" onclick="filterProducts('ceramic')">浏览商品</button>
                            <button class="btn-primary py-2 px-4 rounded-md w-full thai-text hidden" onclick="filterProducts('ceramic')">ดูสินค้า</button>
                        </div>
                    </div>
                    
                    <!-- 丝绸分类 -->
                    <div class="category-card bg-gray-50 rounded-xl overflow-hidden shadow-lg hover:shadow-xl transition duration-300">
                        <div class="h-64 overflow-hidden">
                            <img src="https://p3-doubao-search-sign.byteimg.com/tos-cn-i-be4g95zd3a/1049259660174557189~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=dm8uMPUWJosTHjQnNtYdlfOvfnc%3D" alt="丝绸" class="w-full h-full object-cover transition duration-500 hover:scale-110">
                        </div>
                        <div class="p-6">
                            <h3 class="text-xl font-bold mb-2 chinese-text">丝绸制品</h3>
                            <h3 class="text-xl font-bold mb-2 thai-text hidden">ผลิตภัณฑ์จากผ้าไหม</h3>
                            <p class="text-gray-600 mb-4 chinese-text">高级泰国丝绸，手工编织，图案精美</p>
                            <p class="text-gray-600 mb-4 thai-text hidden">ผ้าไหมไทยคุณภาพสูง ปักจักด้วยมือ ลายละเอียดสวยงาม</p>
                            <button class="btn-primary py-2 px-4 rounded-md w-full chinese-text" onclick="filterProducts('silk')">浏览商品</button>
                            <button class="btn-primary py-2 px-4 rounded-md w-full thai-text hidden" onclick="filterProducts('silk')">ดูสินค้า</button>
                        </div>
                    </div>
                </div>
            </div>
        </section>
        
        <!-- 热门商品 -->
        <section class="py-16 bg-gray-50">
            <div class="container mx-auto px-4">
                <h2 class="text-3xl font-bold text-center mb-12 chinese-text">热门商品</h2>
                <h2 class="text-3xl font-bold text-center mb-12 thai-text hidden">สินค้าขายดี</h2>
                
                <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6" id="featured-products">
                    <!-- 商品卡片将通过JavaScript动态生成 -->
                </div>
                
                <div class="text-center mt-10">
                    <button class="btn-secondary py-2 px-6 rounded-md chinese-text" onclick="showPage('products-page')">查看全部商品</button>
                    <button class="btn-secondary py-2 px-6 rounded-md thai-text hidden" onclick="showPage('products-page')">ดูสินค้าทั้งหมด</button>
                </div>
            </div>
        </section>
        
        <!-- 关于我们简介 -->
        <section class="py-16 bg-white">
            <div class="container mx-auto px-4">
                <div class="flex flex-col md:flex-row items-center">
                    <div class="md:w-1/2 mb-8 md:mb-0">
                        <img src="https://p3-doubao-search-sign.byteimg.com/labis/9be42f7e2fd515b10c02994e40cee637~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=ZRdJu1HIOJ%2BJe8jI7MTzy03spP8%3D" alt="关于我们" class="rounded-lg shadow-lg w-full max-w-md mx-auto">
                    </div>
                    <div class="md:w-1/2 md:pl-12">
                        <h2 class="text-3xl font-bold mb-6 chinese-text">关于我们</h2>
                        <h2 class="text-3xl font-bold mb-6 thai-text hidden">เกี่ยวกับเรา</h2>
                        <p class="text-gray-600 mb-4 chinese-text">我们致力于推广泰国传统手工艺品，连接泰国手工艺人与全球消费者。每一件商品都来自泰国各地的小作坊，由经验丰富的手工艺人精心制作。</p>
                        <p class="text-gray-600 mb-4 thai-text hidden">เราได้รับการส่งเสริมงานชิ้นงานฝีมือไทย เชื่อมโยงช่างฝีมือไทยกับผู้บริโภคทั่วโลก แต่ละชิ้นสินค้ามาจากโรงงานเล็กๆ ทั่วประเทศไทย ทำโดยช่างฝีมือที่มีประสบการณ์</p>
                        <p class="text-gray-600 mb-6 chinese-text">通过购买这些手工艺品，您不仅获得了独特的艺术品，还支持了泰国传统工艺的传承与发展。</p>
                        <p class="text-gray-600 mb-6 thai-text hidden">โดยการซื้อชิ้นงานฝีมือเหล่านี้ คุณไม่เพียงได้รับงานชิ้นงานศิลปะที่เป็นเอกลักษณ์ แต่ยังสนับสนุนการสืบทอดและพัฒนาศิลปะดั้งเดิมของไทยอีกด้วย</p>
                        <button class="btn-primary py-2 px-6 rounded-md chinese-text" onclick="showPage('about-page')">了解更多</button>
                        <button class="btn-primary py-2 px-6 rounded-md thai-text hidden" onclick="showPage('about-page')">เรียนรู้เพิ่มเติม</button>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <!-- 商品列表页 -->
    <div id="products-page" class="page hidden">
        <div class="container mx-auto px-4 py-8">
            <h1 class="text-3xl font-bold mb-8 text-center chinese-text">商品列表</h1>
            <h1 class="text-3xl font-bold mb-8 text-center thai-text hidden">รายการสินค้า</h1>
            
            <!-- 分类筛选 -->
            <div class="flex flex-wrap justify-center mb-8 gap-2">
                <button class="category-btn px-4 py-2 rounded-full bg-gray-200 hover:bg-[#0A2463] hover:text-white transition duration-300 chinese-text active" onclick="filterProducts('all')">全部</button>
                <button class="category-btn px-4 py-2 rounded-full bg-gray-200 hover:bg-[#0A2463] hover:text-white transition duration-300 thai-text hidden active" onclick="filterProducts('all')">ทั้งหมด</button>
                <button class="category-btn px-4 py-2 rounded-full bg-gray-200 hover:bg-[#0A2463] hover:text-white transition duration-300 chinese-text" onclick="filterProducts('woodcarving')">木雕</button>
                <button class="category-btn px-4 py-2 rounded-full bg-gray-200 hover:bg-[#0A2463] hover:text-white transition duration-300 thai-text hidden" onclick="filterProducts('woodcarving')">ไม้แกะสลัก</button>
                <button class="category-btn px-4 py-2 rounded-full bg-gray-200 hover:bg-[#0A2463] hover:text-white transition duration-300 chinese-text" onclick="filterProducts('ceramic')">陶瓷</button>
                <button class="category-btn px-4 py-2 rounded-full bg-gray-200 hover:bg-[#0A2463] hover:text-white transition duration-300 thai-text hidden" onclick="filterProducts('ceramic')">เครื่องปอกใบไม้</button>
                <button class="category-btn px-4 py-2 rounded-full bg-gray-200 hover:bg-[#0A2463] hover:text-white transition duration-300 chinese-text" onclick="filterProducts('silk')">丝绸</button>
                <button class="category-btn px-4 py-2 rounded-full bg-gray-200 hover:bg-[#0A2463] hover:text-white transition duration-300 thai-text hidden" onclick="filterProducts('silk')">ผ้าไหม</button>
            </div>
            
            <!-- 商品网格 -->
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6" id="products-grid">
                <!-- 商品卡片将通过JavaScript动态生成 -->
                <div class="loader" id="products-loader"></div>
            </div>
        </div>
    </div>

    <!-- 商品详情页 -->
    <div id="product-detail-page" class="page hidden">
        <div class="container mx-auto px-4 py-8">
            <button class="mb-6 flex items-center text-[#0A2463] hover:text-[#BF1A2F] transition duration-300" onclick="showPage('products-page')">
                <i class="fas fa-arrow-left mr-2"></i>
                <span class="chinese-text">返回商品列表</span>
                <span class="thai-text hidden">กลับไปยังรายการสินค้า</span>
            </button>
            
            <div id="product-detail" class="hidden">
                <div class="flex flex-col md:flex-row gap-8">
                    <!-- 商品图片 -->
                    <div class="md:w-1/2">
                        <div class="bg-white rounded-lg shadow-lg overflow-hidden">
                            <img id="detail-image" src="" alt="商品图片" class="w-full h-auto">
                        </div>
                    </div>
                    
                    <!-- 商品信息 -->
                    <div class="md:w-1/2">
                        <h1 id="detail-name" class="text-3xl font-bold mb-4 chinese-text"></h1>
                        <h1 id="detail-name-thai" class="text-3xl font-bold mb-4 thai-text hidden"></h1>
                        
                        <div class="flex items-center mb-4">
                            <div class="text-[#E6AF2E] flex">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                            </div>
                            <span id="detail-rating" class="ml-2 text-gray-600">4.5 (120 评价)</span>
                        </div>
                        
                        <p id="detail-price" class="text-2xl font-bold text-[#BF1A2F] mb-6">¥199.00</p>
                        
                        <div class="mb-6">
                            <h2 class="text-xl font-bold mb-2 chinese-text">商品描述</h2>
                            <h2 class="text-xl font-bold mb-2 thai-text hidden">คำอธิบายสินค้า</h2>
                            <p id="detail-description" class="text-gray-600 chinese-text"></p>
                            <p id="detail-description-thai" class="text-gray-600 thai-text hidden"></p>
                        </div>
                        
                        <div class="mb-6">
                            <h2 class="text-xl font-bold mb-2 chinese-text">材质</h2>
                            <h2 class="text-xl font-bold mb-2 thai-text hidden">วัสดุ</h2>
                            <p id="detail-material" class="text-gray-600 chinese-text"></p>
                            <p id="detail-material-thai" class="text-gray-600 thai-text hidden"></p>
                        </div>
                        
                        <div class="mb-8">
                            <h2 class="text-xl font-bold mb-2 chinese-text">尺寸</h2>
                            <h2 class="text-xl font-bold mb-2 thai-text hidden">ขนาด</h2>
                            <p id="detail-size" class="text-gray-600 chinese-text"></p>
                            <p id="detail-size-thai" class="text-gray-600 thai-text hidden"></p>
                        </div>
                        
                        <div class="flex items-center mb-8">
                            <button id="decrease-quantity" class="bg-gray-200 hover:bg-gray-300 w-10 h-10 rounded-l-md flex items-center justify-center">
                                <i class="fas fa-minus"></i>
                            </button>
                            <input type="number" id="quantity" class="w-16 h-10 border-t border-b text-center" value="1" min="1">
                            <button id="increase-quantity" class="bg-gray-200 hover:bg-gray-300 w-10 h-10 rounded-r-md flex items-center justify-center">
                                <i class="fas fa-plus"></i>
                            </button>
                        </div>
                        
                        <button id="add-to-cart" class="btn-accent py-3 px-8 rounded-md w-full text-lg font-medium chinese-text">加入购物车</button>
                        <button id="add-to-cart-thai" class="btn-accent py-3 px-8 rounded-md w-full text-lg font-medium thai-text hidden">เพิ่มลงรถเข็น</button>
                    </div>
                </div>
            </div>
            
            <div class="loader" id="detail-loader"></div>
        </div>
    </div>

    <!-- 购物车页面 -->
    <div id="cart-page" class="page hidden">
        <div class="container mx-auto px-4 py-8">
            <h1 class="text-3xl font-bold mb-8 text-center chinese-text">购物车</h1>
            <h1 class="text-3xl font-bold mb-8 text-center thai-text hidden">รถเข็นสินค้า</h1>
            
            <div id="cart-items" class="bg-white rounded-lg shadow-lg p-6 mb-8">
                <!-- 购物车为空状态 -->
                <div id="empty-cart" class="text-center py-12">
                    <i class="fas fa-shopping-cart text-gray-300 text-5xl mb-4"></i>
                    <p class="text-xl text-gray-500 mb-6 chinese-text">您的购物车还是空的</p>
                    <p class="text-xl text-gray-500 mb-6 thai-text hidden">รถเข็นของคุณยังว่างเปล่า</p>
                    <button class="btn-primary py-2 px-6 rounded-md chinese-text" onclick="showPage('products-page')">去选购商品</button>
                    <button class="btn-primary py-2 px-6 rounded-md thai-text hidden" onclick="showPage('products-page')">ไปเลือกสินค้า</button>
                </div>
                
                <!-- 购物车商品列表 -->
                <div id="cart-list" class="hidden">
                    <!-- 购物车项目将通过JavaScript动态生成 -->
                </div>
            </div>
            
            <!-- 结算信息 -->
            <div id="checkout-info" class="bg-white rounded-lg shadow-lg p-6 hidden">
                <h2 class="text-xl font-bold mb-4 chinese-text">订单摘要</h2>
                <h2 class="text-xl font-bold mb-4 thai-text hidden">สรุปคำสั่งซื้อ</h2>
                
                <div class="flex justify-between mb-2">
                    <span class="text-gray-600 chinese-text">商品总价</span>
                    <span class="text-gray-600 thai-text hidden">รวมราคาสินค้า</span>
                    <span id="subtotal" class="font-medium">¥0.00</span>
                </div>
                
                <div class="flex justify-between mb-2">
                    <span class="text-gray-600 chinese-text">运费</span>
                    <span class="text-gray-600 thai-text hidden">ค่าจัดส่ง</span>
                    <span id="shipping" class="font-medium">¥0.00</span>
                </div>
                
                <div class="border-t border-gray-200 my-4"></div>
                
                <div class="flex justify-between mb-6">
                    <span class="text-xl font-bold chinese-text">总计</span>
                    <span class="text-xl font-bold thai-text hidden">รวมทั้งสิ้น</span>
                    <span id="total" class="text-xl font-bold text-[#BF1A2F]">¥0.00</span>
                </div>
                
                <button id="checkout-btn" class="btn-accent py-3 px-8 rounded-md w-full text-lg font-medium chinese-text">结算</button>
                <button id="checkout-btn-thai" class="btn-accent py-3 px-8 rounded-md w-full text-lg font-medium thai-text hidden">ชำระเงิน</button>
            </div>
        </div>
    </div>

    <!-- 关于我们页面 -->
    <div id="about-page" class="page hidden">
        <div class="container mx-auto px-4 py-8">
            <h1 class="text-3xl font-bold mb-8 text-center chinese-text">关于我们</h1>
            <h1 class="text-3xl font-bold mb-8 text-center thai-text hidden">เกี่ยวกับเรา</h1>
            
            <div class="max-w-4xl mx-auto">
                <div class="bg-white rounded-lg shadow-lg p-8 mb-8">
                    <h2 class="text-2xl font-bold mb-4 chinese-text">我们的故事</h2>
                    <h2 class="text-2xl font-bold mb-4 thai-text hidden">เรื่องราวของเรา</h2>
                    <p class="text-gray-600 mb-4 chinese-text">泰国手工艺品店成立于2010年，是一家致力于推广泰国传统手工艺品的电商平台。我们的创始人是一位热爱泰国文化的中国人，在多次访问泰国后，被当地丰富多样的手工艺品所吸引。</p>
                    <p class="text-gray-600 mb-4 thai-text hidden">ร้านงานชิ้นงานฝีมือไทยก่อตั้งขึ้นในปี 2010 เป็นแพลตฟอร์มอีคอมเมิร์ซที่มุ่งมั่นส่งเสริมงานชิ้นงานฝีมือไทย ประธานของเราเป็นคนจีนที่รักวัฒนธรรมไทย หลังจากเยี่ยมชมประเทศไทยหลายครั้ง ตกหลุมรักงานชิ้นงานฝีมือที่หลากหลายในที่นั่น</p>
                    <p class="text-gray-600 mb-4 chinese-text">我们的使命是连接泰国手工艺人与全球消费者，让更多人了解和欣赏泰国传统工艺的魅力。每一件商品都来自泰国各地的小作坊，由经验丰富的手工艺人精心制作。</p>
                    <p class="text-gray-600 mb-4 thai-text hidden">พันธกิจของเรา는 เชื่อมโยงช่างฝีมือไทยกับผู้บริโภคทั่วโลก เพื่อให้คนมากขึ้นเข้าใจและชื่นชมเสน่ห์ของศิลปะดั้งเดิมไทย แต่ละชิ้นสินค้ามาจากโรงงานเล็กๆ ทั่วประเทศไทย ทำโดยช่างฝีมือที่มีประสบการณ์</p>
                </div>
                
                <div class="bg-white rounded-lg shadow-lg p-8 mb-8">
                    <h2 class="text-2xl font-bold mb-4 chinese-text">我们的价值观</h2>
                    <h2 class="text-2xl font-bold mb-4 thai-text hidden">ค่านิยมของเรา</h2>
                    
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                        <div class="text-center">
                            <div class="bg-[#0A2463] text-white rounded-full w-16 h-16 flex items-center justify-center mx-auto mb-4">
                                <i class="fas fa-handshake text-2xl"></i>
                            </div>
                            <h3 class="text-xl font-bold mb-2 chinese-text">公平贸易</h3>
                            <h3 class="text-xl font-bold mb-2 thai-text hidden">การค้าfairtrade</h3>
                            <p class="text-gray-600 chinese-text">我们确保手工艺人获得公平的报酬，支持可持续发展。</p>
                            <p class="text-gray-600 thai-text hidden">เราให้ความมั่นใจว่าช่างฝีมือได้รับเงินเดือนที่ยุติธรรม และสนับสนุนการพัฒนาที่ยั่งยืน</p>
                        </div>
                        
                        <div class="text-center">
                            <div class="bg-[#0A2463] text-white rounded-full w-16 h-16 flex items-center justify-center mx-auto mb-4">
                                <i class="fas fa-hammer text-2xl"></i>
                            </div>
                            <h3 class="text-xl font-bold mb-2 chinese-text">传统工艺</h3>
                            <h3 class="text-xl font-bold mb-2 thai-text hidden">ศิลปะดั้งเดิม</h3>
                            <p class="text-gray-600 chinese-text">我们致力于保护和传承泰国传统手工艺技术。</p>
                            <p class="text-gray-600 thai-text hidden">เราได้รับการพยายามที่จะปกป้องและสืบทอดเทคนิคฝีมือไทยดั้งเดิม</p>
                        </div>
                        
                        <div class="text-center">
                            <div class="bg-[#0A2463] text-white rounded-full w-16 h-16 flex items-center justify-center mx-auto mb-4">
                                <i class="fas fa-leaf text-2xl"></i>
                            </div>
                            <h3 class="text-xl font-bold mb-2 chinese-text">环保责任</h3>
                            <h3 class="text-xl font-bold mb-2 thai-text hidden">ความรับผิดชอบต่อสิ่งแวดล้อม</h3>
                            <p class="text-gray-600 chinese-text">我们优先选择环保材料和可持续生产方法。</p>
                            <p class="text-gray-600 thai-text hidden">เราเลือกวัสดุที่เป็นมิตรกับสิ่งแวดล้อมและวิธีการผลิตที่ยั่งยืนให้เป็นอันดับแรก</p>
                        </div>
                    </div>
                </div>
                
                <div class="bg-white rounded-lg shadow-lg p-8">
                    <h2 class="text-2xl font-bold mb-4 chinese-text">联系我们</h2>
                    <h2 class="text-2xl font-bold mb-4 thai-text hidden">ติดต่อเรา</h2>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div>
                            <h3 class="text-xl font-bold mb-2 chinese-text">联系方式</h3>
                            <h3 class="text-xl font-bold mb-2 thai-text hidden">ข้อมูลการติดต่อ</h3>
                            
                            <div class="flex items-center mb-4">
                                <i class="fas fa-map-marker-alt text-[#0A2463] w-6"></i>
                                <span class="ml-2 text-gray-600 chinese-text">北京市朝阳区建国路88号</span>
                                <span class="ml-2 text-gray-600 thai-text hidden">เลขที่ 88 ถนนกุสุโลก朝阳区 กรุงปักกิ่ง</span>
                            </div>
                            
                            <div class="flex items-center mb-4">
                                <i class="fas fa-phone text-[#0A2463] w-6"></i>
                                <span class="ml-2 text-gray-600">+86 10 8888 8888</span>
                            </div>
                            
                            <div class="flex items-center mb-4">
                                <i class="fas fa-envelope text-[#0A2463] w-6"></i>
                                <span class="ml-2 text-gray-600">info@thaicrafts.com</span>
                            </div>
                            
                            <div class="flex items-center">
                                <i class="fas fa-clock text-[#0A2463] w-6"></i>
                                <span class="ml-2 text-gray-600 chinese-text">周一至周日 9:00-18:00</span>
                                <span class="ml-2 text-gray-600 thai-text hidden">จันทร์ถึงอาทิตย์ 9:00-18:00</span>
                            </div>
                        </div>
                        
                        <div>
                            <h3 class="text-xl font-bold mb-2 chinese-text">留言给我们</h3>
                            <h3 class="text-xl font-bold mb-2 thai-text hidden">ส่งข้อความถึงเรา</h3>
                            
                            <form id="contact-form">
                                <div class="mb-4">
                                    <input type="text" placeholder="您的姓名" class="w-full px-4 py-2 rounded-md border border-gray-300 focus:outline-none focus:ring-2 focus:ring-[#0A2463] chinese-placeholder" placeholder-chinese="您的姓名">
                                    <input type="text" placeholder="ชื่อของคุณ" class="w-full px-4 py-2 rounded-md border border-gray-300 focus:outline-none focus:ring-2 focus:ring-[#0A2463] thai-placeholder hidden" placeholder-thai="ชื่อของคุณ">
                                </div>
                                
                                <div class="mb-4">
                                    <input type="email" placeholder="您的邮箱" class="w-full px-4 py-2 rounded-md border border-gray-300 focus:outline-none focus:ring-2 focus:ring-[#0A2463] chinese-placeholder" placeholder-chinese="您的邮箱">
                                    <input type="email" placeholder="อีเมลของคุณ" class="w-full px-4 py-2 rounded-md border border-gray-300 focus:outline-none focus:ring-2 focus:ring-[#0A2463] thai-placeholder hidden" placeholder-thai="อีเมลของคุณ">
                                </div>
                                
                                <div class="mb-4">
                                    <textarea placeholder="您的留言" rows="4" class="w-full px-4 py-2 rounded-md border border-gray-300 focus:outline-none focus:ring-2 focus:ring-[#0A2463] chinese-placeholder" placeholder-chinese="您的留言"></textarea>
                                    <textarea placeholder="ข้อความของคุณ" rows="4" class="w-full px-4 py-2 rounded-md border border-gray-300 focus:outline-none focus:ring-2 focus:ring-[#0A2463] thai-placeholder hidden" placeholder-thai="ข้อความของคุณ"></textarea>
                                </div>
                                
                                <button type="submit" class="btn-primary py-2 px-6 rounded-md w-full chinese-text">发送留言</button>
                                <button type="submit" class="btn-primary py-2 px-6 rounded-md w-full thai-text hidden">ส่งข้อความ</button>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- 页脚 -->
    <footer class="bg-[#0A2463] text-white py-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div>
                    <div class="flex items-center mb-4">
                        <img src="https://p3-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/71b75c301c4e42888ebf9c99bd30170a~tplv-a9rns2rl98-image.image?rcl=202510241552353F9BAC45AC21545C359B&rk3s=8e244e95&rrcfp=f06b921b&x-expires=1763884385&x-signature=YDDkUgEkI%2Bj%2BP17GTeXDZmMwjjY%3D" alt="泰国手工艺品" class="h-10 w-10">
                        <div class="ml-3">
                            <h3 class="text-lg font-bold chinese-text">泰国手工艺品</h3>
                            <h3 class="text-lg font-bold thai-text hidden">งานชิ้นงานฝีมือไทย</h3>
                        </div>
                    </div>
                    <p class="text-gray-300 mb-4 chinese-text">探索泰国传统手工艺品的魅力，感受异国文化的独特风情。</p>
                    <p class="text-gray-300 mb-4 thai-text hidden">สำรวจเสน่ห์ของงานชิ้นงานฝีมือไทยดั้งเดิม และสัมผัสกับวัฒนธรรมต่างประเทศที่เป็นเอกลักษณ์</p>
                    <div class="flex space-x-4">
                        <a href="#" class="text-white hover:text-[#E6AF2E] transition duration-300">
                            <i class="fab fa-facebook-f"></i>
                        </a>
                        <a href="#" class="text-white hover:text-[#E6AF2E] transition duration-300">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <a href="#" class="text-white hover:text-[#E6AF2E] transition duration-300">
                            <i class="fab fa-twitter"></i>
                        </a>
                        <a href="#" class="text-white hover:text-[#E6AF2E] transition duration-300">
                            <i class="fab fa-weixin"></i>
                        </a>
                    </div>
                </div>
                
                <div>
                    <h3 class="text-lg font-bold mb-4 chinese-text">快速链接</h3>
                    <h3 class="text-lg font-bold mb-4 thai-text hidden">ลิงก์รวดเร็ว</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 chinese-text" onclick="showPage('home-page')">首页</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 thai-text hidden" onclick="showPage('home-page')">หน้าแรก</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 chinese-text" onclick="showPage('products-page')">商品列表</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 thai-text hidden" onclick="showPage('products-page')">รายการสินค้า</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 chinese-text" onclick="showPage('about-page')">关于我们</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 thai-text hidden" onclick="showPage('about-page')">เกี่ยวกับเรา</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-lg font-bold mb-4 chinese-text">商品分类</h3>
                    <h3 class="text-lg font-bold mb-4 thai-text hidden">หมวดหมู่สินค้า</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 chinese-text" onclick="filterProducts('woodcarving')">木雕</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 thai-text hidden" onclick="filterProducts('woodcarving')">ไม้แกะสลัก</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 chinese-text" onclick="filterProducts('ceramic')">陶瓷</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 thai-text hidden" onclick="filterProducts('ceramic')">เครื่องปอกใบไม้</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 chinese-text" onclick="filterProducts('silk')">丝绸</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 thai-text hidden" onclick="filterProducts('silk')">ผ้าไหม</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-lg font-bold mb-4 chinese-text">客户服务</h3>
                    <h3 class="text-lg font-bold mb-4 thai-text hidden">บริการลูกค้า</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 chinese-text">购物指南</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 thai-text hidden">คู่มือการช้อปปิ้ง</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 chinese-text">支付方式</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 thai-text hidden">วิธีการชำระเงิน</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 chinese-text">配送信息</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 thai-text hidden">ข้อมูลการจัดส่ง</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 chinese-text">退换政策</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition duration-300 thai-text hidden">นโยบายการคืนสินค้า</a></li>
                    </ul>
                </div>
            </div>
            
            <div class="border-t border-gray-700 mt-8 pt-8 text-center">
                <p class="text-gray-400 chinese-text">&copy; 2023 泰国手工艺品. 保留所有权利.</p>
                <p class="text-gray-400 thai-text hidden">&copy; 2023 งานชิ้นงานฝีมือไทย. สงวนลิขสิทธิ์ทั้งหมด.</p>
            </div>
        </div>
    </footer>

    <!-- 返回顶部按钮 -->
    <button id="back-to-top" class="fixed bottom-8 right-8 bg-[#0A2463] text-white w-12 h-12 rounded-full flex items-center justify-center shadow-lg opacity-0 invisible transition-all duration-300">
        <i class="fas fa-arrow-up"></i>
    </button>

    <!-- JavaScript -->
    <script>
        // 商品数据
        const products = [
            {
                id: 1,
                name: "泰国实木小象摆件",
                nameThai: "ปั้นช้างไม้ดั้งเดิมจากประเทศไทย",
                category: "woodcarving",
                price: 199.00,
                rating: 4.8,
                reviewCount: 120,
                image: "https://p3-doubao-search-sign.byteimg.com/labis/967459c646e3f56e59079ccf145e2457~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=ka9XI7uciMBNroW3%2BxtHAE2feik%3D",
                description: "精美的泰国实木小象摆件，手工雕刻，栩栩如生。象征吉祥如意，是家居装饰的理想选择。",
                descriptionThai: "ปั้นช้างไม้ดั้งเดิมจากประเทศไทย ที่แกะสลักด้วยมือ มีชีวิตชีวา เป็นสัญลักษณ์ของความโชคดีและความสุข เหมาะสำหรับการตกแต่งบ้าน",
                material: "天然柚木",
                materialThai: "ไม้สีชมพูธรรมชาติ",
                size: "15cm x 10cm x 20cm",
                sizeThai: "15 ซม. x 10 ซม. x 20 ซม.",
                featured: true
            },
            {
                id: 2,
                name: "泰国木雕犀牛摆件",
                nameThai: "ปั้นแรดไม้แกะสลักไทย",
                category: "woodcarving",
                price: 299.00,
                rating: 4.7,
                reviewCount: 98,
                image: "https://p3-doubao-search-sign.byteimg.com/labis/2567e97c4929b88fef5e6ed5862b5b20~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=hNYVKOCe1euy3dce8MMKwHgRUkA%3D",
                description: "泰国传统木雕犀牛摆件，手工雕刻，工艺精湛。犀牛象征力量和勇气，是办公室或家居的独特装饰。",
                descriptionThai: "ปั้นแรดไม้แกะสลักแบบดั้งเดิมของไทย ที่แกะสลักด้วยมือ มีฝีมือฝีมืออาชีพแกร่งแกร่ง แรดเป็นสัญลักษณ์ของกำลังและความกล้าหาญ เป็นการตกแต่งที่เป็นเอกลักษณ์สำหรับสำนักงานหรือบ้าน",
                material: "橡胶木",
                materialThai: "ไม้ยาง",
                size: "25cm x 12cm x 15cm",
                sizeThai: "25 ซม. x 12 ซม. x 15 ซม.",
                featured: true
            },
            {
                id: 3,
                name: "泰国木雕象鼻财神",
                nameThai: "พระพิฆเนศไม้แกะสลักไทย",
                category: "woodcarving",
                price: 399.00,
                rating: 4.9,
                reviewCount: 156,
                image: "https://p3-doubao-search-sign.byteimg.com/labis/9be42f7e2fd515b10c02994e40cee637~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=ZRdJu1HIOJ%2BJe8jI7MTzy03spP8%3D",
                description: "泰国进口木雕象鼻财神，手工雕刻，镀金装饰。象鼻财神是财富和好运的象征，适合家居供奉或收藏。",
                descriptionThai: "พระพิฆเนศไม้แกะสลักนำเข้า จากประเทศไทย ที่แกะสลักด้วยมือ และตกแต่งด้วยทองคำ พระพิฆเนศเป็นสัญลักษณ์ของความร่ำรวยและโชคดี เหมาะสำหรับการบูชาหรือสะสม在家里",
                material: "柚木，镀金",
                materialThai: "ไม้สีชมพู ทองคำ",
                size: "20cm x 15cm x 30cm",
                sizeThai: "20 ซม. x 15 ซม. x 30 ซม.",
                featured: false
            },
            {
                id: 4,
                name: "泰国柚木莲花木雕板",
                nameThai: "กระดานไม้สีชมพูดอกบัวแกะสลักไทย",
                category: "woodcarving",
                price: 249.00,
                rating: 4.6,
                reviewCount: 87,
                image: "https://p3-doubao-search-sign.byteimg.com/labis/e68a338f7e8a45f3c4d395a1ff28eadf~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=6CsH%2Bgkk1lo1fA5zR%2Fkop4oNEC8%3D",
                description: "泰国传统柚木莲花木雕板，手工雕刻，精美绝伦。可作为墙面装饰，增添东南亚风情。",
                descriptionThai: "กระดานไม้สีชมพูดอกบัวแกะสลักแบบดั้งเดิมของไทย ที่แกะสลักด้วยมือ สวยงามที่สุด สามารถใช้เป็นการตกแต่งผนัง เพิ่มความรู้สึกของ东南เอเชีย",
                material: "柚木",
                materialThai: "ไม้สีชมพู",
                size: "40cm x 40cm",
                sizeThai: "40 ซม. x 40 ซม.",
                featured: false
            },
            {
                id: 5,
                name: "泰国陶瓷佛像摆件",
                nameThai: "ปั้นพระพุทธรูปเซรามิคไทย",
                category: "ceramic",
                price: 299.00,
                rating: 4.8,
                reviewCount: 132,
                image: "https://p3-doubao-search-sign.byteimg.com/labis/3d400a36ef0d88cd48027f2b979b0978~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=hN7GdtxgJB%2FcLEcsmW9rSLCOjxI%3D",
                description: "泰国陶瓷释迦摩尼佛像摆件，手工制作，工艺精湛。适合家居供奉或禅意装饰。",
                descriptionThai: "ปั้นพระพุทธรูปเจ้าฟ้าเสกยมณีเซรามิคไทย ที่ทำด้วยมือ มีฝีมือฝีมืออาชีพแกร่งแกร่ง เหมาะสำหรับการบูชาหรือการตกแต่งแบบ禅意在家里",
                material: "陶瓷",
                materialThai: "เซรามิค",
                size: "18cm x 15cm x 25cm",
                sizeThai: "18 ซม. x 15 ซม. x 25 ซม.",
                featured: true
            },
            {
                id: 6,
                name: "泰国金陶瓷装饰",
                nameThai: "ตกแต่งเซรามิคทองไทย",
                category: "ceramic",
                price: 149.00,
                rating: 4.5,
                reviewCount: 76,
                image: "https://p3-doubao-search-sign.byteimg.com/labis/b87e64d279d3ea5ed009722d32c0f6ef~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=Bo3pO6RsnaFXlfLgoH3PVEzuidM%3D",
                description: "泰国金陶瓷风格装饰品，手工制作，金色点缀。适合家居装饰，增添奢华感。",
                descriptionThai: "ตกแต่งแบบเซรามิคทองไทย ที่ทำด้วยมือ มีจุดสีเหลืองทอง เพิ่มความหรูหราสำหรับการตกแต่งบ้าน",
                material: "陶瓷，金粉",
                materialThai: "เซรามิค ผงทอง",
                size: "12cm x 12cm x 15cm",
                sizeThai: "12 ซม. x 12 ซม. x 15 ซม.",
                featured: false
            },
            {
                id: 7,
                name: "泰国莲花陶瓷香薰灯",
                nameThai: "ไฟ熏ชันดอกบัวเซรามิคไทย",
                category: "ceramic",
                price: 129.00,
                rating: 4.7,
                reviewCount: 105,
                image: "https://p3-doubao-search-sign.byteimg.com/tos-cn-i-be4g95zd3a/960050681162629150~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=f3ueHJlu5H3KWa6k56nqKSbrv84%3D",
                description: "泰国手工陶瓷香薰灯，莲花造型，精致典雅。可用于香薰精油，营造温馨氛围。",
                descriptionThai: "ไฟ熏ชันเซรามิคทำด้วยมือจากประเทศไทย รูปแบบดอกบัว สวยงามและงดงาม สามารถใช้สำหรับน้ำมันหอมสร้างบรรยากาศอบอุ่น",
                material: "陶瓷",
                materialThai: "เซรามิค",
                size: "15cm x 15cm x 20cm",
                sizeThai: "15 ซม. x 15 ซม. x 20 ซม.",
                featured: true
            },
            {
                id: 8,
                name: "泰国丝绸面料",
                nameThai: "ผ้าไหมไทย",
                category: "silk",
                price: 199.00,
                rating: 4.9,
                reviewCount: 145,
                image: "https://p3-doubao-search-sign.byteimg.com/tos-cn-i-be4g95zd3a/1049259660174557189~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=dm8uMPUWJosTHjQnNtYdlfOvfnc%3D",
                description: "泰国高级丝绸面料，手工编织，图案精美。可用于制作服装、围巾或家居装饰。",
                descriptionThai: "ผ้าไหมคุณภาพสูงจากประเทศไทย ปักจักด้วยมือ ลายละเอียดสวยงาม สามารถใช้สำหรับทำเสื้อผ้า บาน หรือการตกแต่งบ้าน",
                material: "100%桑蚕丝",
                materialThai: "ไหมพรม 100%",
                size: "1.5m x 1m",
                sizeThai: "1.5 ม. x 1 ม.",
                featured: true
            },
            {
                id: 9,
                name: "泰国丝绸围巾",
                nameThai: "ผ้าไหมสคาร์ฟไทย",
                category: "silk",
                price: 159.00,
                rating: 4.7,
                reviewCount: 112,
                image: "https://p3-doubao-search-sign.byteimg.com/tos-cn-i-be4g95zd3a/959743625377480726~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=ecQqoj95q3fEguIpBPnitwL7JiQ%3D",
                description: "泰国手工丝绸围巾，图案精美，色彩鲜艳。是时尚配饰，也是送礼佳品。",
                descriptionThai: "ผ้าไหมสคาร์ฟทำด้วยมือจากประเทศไทย ลายละเอียดสวยงาม สีสันสดใส เป็นเครื่องประดับแฟชั่นและของขวัญที่ดี",
                material: "100%桑蚕丝",
                materialThai: "ไหมพรม 100%",
                size: "180cm x 70cm",
                sizeThai: "180 ซม. x 70 ซม.",
                featured: false
            },
            {
                id: 10,
                name: "泰国丝绸桌布",
                nameThai: "ผ้าโต๊ะผ้าไหมไทย",
                category: "silk",
                price: 249.00,
                rating: 4.8,
                reviewCount: 93,
                image: "https://p3-doubao-search-sign.byteimg.com/tos-cn-i-be4g95zd3a/1062107556615028811~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1776844366&x-signature=cwemNUQ6j8nnhDvKV8qW4v7kzuw%3D",
                description: "泰国手工丝绸桌布，精美图案，高档材质。为餐桌增添奢华感和东南亚风情。",
                descriptionThai: "ผ้าโต๊ะผ้าไหมทำด้วยมือจากประเทศไทย ลายละเอียดสวยงาม วัสดุคุณภาพสูง เพิ่มความหรูหราอย่างยิ่งและบรรยากาศของ东南เอเชียให้กับโต๊ะอาหาร",
                material: "100%桑蚕丝",
                materialThai: "ไหมพรม 100%",
                size: "140cm x 220cm",
                sizeThai: "140 ซม. x 220 ซม.",
                featured: false
            }
        ];

        // 购物车数据
        let cart = [];
        
        // 当前语言
        let currentLanguage = 'chinese';
        
        // 当前页面
        let currentPage = 'home-page';
        
        // 当前商品分类
        let currentCategory = 'all';
        
        // DOM 加载完成后执行
        document.addEventListener('DOMContentLoaded', function() {
            // 初始化页面
            initPage();
            
            // 绑定事件
            bindEvents();
        });
        
        // 初始化页面
        function initPage() {
            // 加载热门商品
            loadFeaturedProducts();
            
            // 加载商品列表
            loadProducts();
            
            // 更新购物车计数
            updateCartCount();
        }
        
        // 绑定事件
        function bindEvents() {
            // 语言切换按钮
            document.getElementById('chinese-btn').addEventListener('click', function() {
                changeLanguage('chinese');
            });
            
            document.getElementById('thai-btn').addEventListener('click', function() {
                changeLanguage('thai');
            });
            
            // 移动端菜单按钮
            document.getElementById('mobile-menu-btn').addEventListener('click', function() {
                const mobileMenu = document.getElementById('mobile-menu');
                mobileMenu.classList.toggle('hidden');
            });
            
            // 返回顶部按钮
            window.addEventListener('scroll', function() {
                const backToTopBtn = document.getElementById('back-to-top');
                if (window.pageYOffset > 300) {
                    backToTopBtn.classList.remove('opacity-0', 'invisible');
                    backToTopBtn.classList.add('opacity-100', 'visible');
                } else {
                    backToTopBtn.classList.remove('opacity-100', 'visible');
                    backToTopBtn.classList.add('opacity-0', 'invisible');
                }
            });
            
            document.getElementById('back-to-top').addEventListener('click', function() {
                window.scrollTo({
                    top: 0,
                    behavior: 'smooth'
                });
            });
            
            // 购物车按钮
            document.getElementById('cart-btn').addEventListener('click', function() {
                showPage('cart-page');
                updateCartUI();
            });
            
            // 商品数量调整按钮
            document.getElementById('decrease-quantity').addEventListener('click', function() {
                const quantityInput = document.getElementById('quantity');
                if (quantityInput.value > 1) {
                    quantityInput.value = parseInt(quantityInput.value) - 1;
                }
            });
            
            document.getElementById('increase-quantity').addEventListener('click', function() {
                const quantityInput = document.getElementById('quantity');
                quantityInput.value = parseInt(quantityInput.value) + 1;
            });
            
            // 加入购物车按钮
            document.getElementById('add-to-cart').addEventListener('click', addToCart);
            document.getElementById('add-to-cart-thai').addEventListener('click', addToCart);
            
            // 结算按钮
            document.getElementById('checkout-btn').addEventListener('click', checkout);
            document.getElementById('checkout-btn-thai').addEventListener('click', checkout);
            
            // 联系表单提交
            document.getElementById('contact-form').addEventListener('submit', function(e) {
                e.preventDefault();
                alert(currentLanguage === 'chinese' ? '留言已发送，我们会尽快回复您！' : 'ข้อความถูกส่งแล้ว เราจะติดต่อกลับคุณโดยเร็วที่สุด!');
                this.reset();
            });
        }
        
        // 切换语言
        function changeLanguage(language) {
            currentLanguage = language;
            
            // 更新语言按钮样式
            if (language === 'chinese') {
                document.getElementById('chinese-btn').classList.add('bg-[#0A2463]', 'text-white');
                document.getElementById('chinese-btn').classList.remove('bg-gray-200', 'text-gray-700');
                document.getElementById('thai-btn').classList.add('bg-gray-200', 'text-gray-700');
                document.getElementById('thai-btn').classList.remove('bg-[#0A2463]', 'text-white');
            } else {
                document.getElementById('thai-btn').classList.add('bg-[#0A2463]', 'text-white');
                document.getElementById('thai-btn').classList.remove('bg-gray-200', 'text-gray-700');
                document.getElementById('chinese-btn').classList.add('bg-gray-200', 'text-gray-700');
                document.getElementById('chinese-btn').classList.remove('bg-[#0A2463]', 'text-white');
            }
            
            // 显示/隐藏对应语言的文本
            document.querySelectorAll('.chinese-text').forEach(el => {
                el.classList.toggle('hidden', language !== 'chinese');
            });
            
            document.querySelectorAll('.thai-text').forEach(el => {
                el.classList.toggle('hidden', language !== 'thai');
            });
            
            // 处理占位符
            document.querySelectorAll('.chinese-placeholder').forEach(el => {
                if (el.hasAttribute('placeholder-chinese')) {
                    el.placeholder = el.getAttribute('placeholder-chinese');
                }
            });
            
            document.querySelectorAll('.thai-placeholder').forEach(el => {
                if (el.hasAttribute('placeholder-thai')) {
                    el.placeholder = el.getAttribute('placeholder-thai');
                }
            });
            
            // 如果当前在商品详情页，更新商品详情
            if (currentPage === 'product-detail-page') {
                const productId = parseInt(localStorage.getItem('currentProductId'));
                const product = products.find(p => p.id === productId);
                if (product) {
                    updateProductDetail(product);
                }
            }
            
            // 如果当前在购物车页面，更新购物车UI
            if (currentPage === 'cart-page') {
                updateCartUI();
            }
        }
        
        // 显示页面
        function showPage(pageId) {
            // 隐藏所有页面
            document.querySelectorAll('.page').forEach(page => {
                page.classList.add('hidden');
            });
            
            // 显示指定页面
            document.getElementById(pageId).classList.remove('hidden');
            currentPage = pageId;
            
            // 关闭移动端菜单
            document.getElementById('mobile-menu').classList.add('hidden');
            
            // 滚动到顶部
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
            
            // 如果是商品列表页，加载商品
            if (pageId === 'products-page') {
                loadProducts();
            }
            
            // 如果是购物车页面，更新购物车UI
            if (pageId === 'cart-page') {
                updateCartUI();
            }
        }
        
        // 加载热门商品
        function loadFeaturedProducts() {
            const featuredProductsContainer = document.getElementById('featured-products');
            featuredProductsContainer.innerHTML = '';
            
            const featuredProducts = products.filter(product => product.featured);
            
            featuredProducts.forEach(product => {
                const productCard = createProductCard(product);
                featuredProductsContainer.appendChild(productCard);
            });
        }
        
        // 加载商品列表
        function loadProducts() {
            const productsGrid = document.getElementById('products-grid');
            const loader = document.getElementById('products-loader');
            
            // 显示加载动画
            loader.classList.remove('hidden');
            productsGrid.innerHTML = '';
            
            // 模拟加载延迟
            setTimeout(() => {
                // 根据当前分类筛选商品
                let filteredProducts = products;
                if (currentCategory !== 'all') {
                    filteredProducts = products.filter(product => product.category === currentCategory);
                }
                
                // 如果没有商品，显示提示信息
                if (filteredProducts.length === 0) {
                    loader.classList.add('hidden');
                    const noProductsMsg = document.createElement('div');
                    noProductsMsg.className = 'col-span-full text-center py-12';
                    noProductsMsg.innerHTML = `
                        <i class="fas fa-box-open text-gray-300 text-5xl mb-4"></i>
                        <p class="text-xl text-gray-500 chinese-text">没有找到商品</p>
                        <p class="text-xl text-gray-500 thai-text hidden">ไม่พบสินค้า</p>
                    `;
                    productsGrid.appendChild(noProductsMsg);
                    return;
                }
                
                // 创建商品卡片
                filteredProducts.forEach(product => {
                    const productCard = createProductCard(product);
                    productsGrid.appendChild(productCard);
                });
                
                // 隐藏加载动画
                loader.classList.add('hidden');
            }, 800);
        }
        
        // 创建商品卡片
        function createProductCard(product) {
            const card = document.createElement('div');
            card.className = 'product-card bg-white rounded-lg shadow-md overflow-hidden';
            card.innerHTML = `
                <div class="relative overflow-hidden h-64">
                    <img src="${product.image}" alt="${product.name}" class="product-image w-full h-full object-cover">
                    <div class="absolute top-2 right-2 bg-[#E6AF2E] text-[#343A40] text-xs font-bold px-2 py-1 rounded">
                        ${product.rating} <i class="fas fa-star ml-1"></i>
                    </div>
                </div>
                <div class="p-4">
                    <h3 class="text-lg font-bold mb-2 chinese-text">${product.name}</h3>
                    <h3 class="text-lg font-bold mb-2 thai-text hidden">${product.nameThai}</h3>
                    <div class="flex justify-between items-center">
                        <p class="text-[#BF1A2F] font-bold">¥${product.price.toFixed(2)}</p>
                        <button class="btn-primary py-1 px-3 rounded-md text-sm chinese-text" onclick="showProductDetail(${product.id})">查看详情</button>
                        <button class="btn-primary py-1 px-3 rounded-md text-sm thai-text hidden" onclick="showProductDetail(${product.id})">ดูรายละเอียด</button>
                    </div>
                </div>
            `;
            return card;
        }
        
        // 筛选商品
        function filterProducts(category) {
            currentCategory = category;
            
            // 更新分类按钮样式
            document.querySelectorAll('.category-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // 显示商品列表页
            showPage('products-page');
            
            // 加载筛选后的商品
            loadProducts();
        }
        
        // 显示商品详情
        function showProductDetail(productId) {
            const product = products.find(p => p.id === productId);
            if (!product) return;
            
            // 存储当前商品ID
            localStorage.setItem('currentProductId', productId);
            
            // 显示商品详情页
            showPage('product-detail-page');
            
            const productDetail = document.getElementById('product-detail');
            const detailLoader = document.getElementById('detail-loader');
            
            // 显示加载动画
            detailLoader.classList.remove('hidden');
            productDetail.classList.add('hidden');
            
            // 模拟加载延迟
            setTimeout(() => {
                updateProductDetail(product);
                
                // 隐藏加载动画，显示商品详情
                detailLoader.classList.add('hidden');
                productDetail.classList.remove('hidden');
            }, 800);
        }
        
        // 更新商品详情
        function updateProductDetail(product) {
            document.getElementById('detail-image').src = product.image;
            document.getElementById('detail-image').alt = product.name;
            
            document.getElementById('detail-name').textContent = product.name;
            document.getElementById('detail-name-thai').textContent = product.nameThai;
            
            document.getElementById('detail-rating').textContent = `${product.rating.toFixed(1)} (${product.reviewCount} ${currentLanguage === 'chinese' ? '评价' : 'รีวิว'})`;
            document.getElementById('detail-price').textContent = `¥${product.price.toFixed(2)}`;
            
            document.getElementById('detail-description').textContent = product.description;
            document.getElementById('detail-description-thai').textContent = product.descriptionThai;
            
            document.getElementById('detail-material').textContent = product.material;
            document.getElementById('detail-material-thai').textContent = product.materialThai;
            
            document.getElementById('detail-size').textContent = product.size;
            document.getElementById('detail-size-thai').textContent = product.sizeThai;
            
            // 重置数量
            document.getElementById('quantity').value = 1;
        }
        
        // 加入购物车
        function addToCart() {
            const productId = parseInt(localStorage.getItem('currentProductId'));
            const product = products.find(p => p.id === productId);
            if (!product) return;
            
            const quantity = parseInt(document.getElementById('quantity').value);
            
            // 检查购物车中是否已有该商品
            const cartItem = cart.find(item => item.id === productId);
            if (cartItem) {
                cartItem.quantity += quantity;
            } else {
                cart.push({
                    id: product.id,
                    name: product.name,
                    nameThai: product.nameThai,
                    image: product.image,
                    price: product.price,
                    quantity: quantity
                });
            }
            
            // 保存购物车数据
            localStorage.setItem('cart', JSON.stringify(cart));
            
            // 更新购物车计数
            updateCartCount();
            
            // 显示添加成功提示
            const cartBtn = document.getElementById('cart-btn');
            cartBtn.classList.add('cart-bounce');
            setTimeout(() => {
                cartBtn.classList.remove('cart-bounce');
            }, 500);
            
            // 显示提示信息
            alert(currentLanguage === 'chinese' ? '商品已成功加入购物车！' : 'สินค้าถูกเพิ่มลงรถเข็นเรียบร้อยแล้ว!');
        }
        
        // 更新购物车计数
        function updateCartCount() {
            // 从本地存储加载购物车数据
            const savedCart = localStorage.getItem('cart');
            if (savedCart) {
                cart = JSON.parse(savedCart);
            }
            
            const cartCount = document.getElementById('cart-count');
            const totalItems = cart.reduce((total, item) => total + item.quantity, 0);
            cartCount.textContent = totalItems;
        }
        
        // 更新购物车UI
        function updateCartUI() {
            const cartList = document.getElementById('cart-list');
            const emptyCart = document.getElementById('empty-cart');
            const checkoutInfo = document.getElementById('checkout-info');
            
            // 从本地存储加载购物车数据
            const savedCart = localStorage.getItem('cart');
            if (savedCart) {
                cart = JSON.parse(savedCart);
            }
            
            // 如果购物车为空，显示空购物车提示
            if (cart.length === 0) {
                cartList.classList.add('hidden');
                emptyCart.classList.remove('hidden');
                checkoutInfo.classList.add('hidden');
                return;
            }
            
            // 显示购物车商品列表和结算信息
            cartList.classList.remove('hidden');
            emptyCart.classList.add('hidden');
            checkoutInfo.classList.remove('hidden');
            
            // 清空购物车列表
            cartList.innerHTML = '';
            
            // 添加购物车商品
            cart.forEach(item => {
                const cartItem = document.createElement('div');
                cartItem.className = 'cart-item flex flex-col md:flex-row items-center py-4 border-b border-gray-200';
                cartItem.innerHTML = `
                    <div class="md:w-1/4 mb-4 md:mb-0">
                        <img src="${item.image}" alt="${item.name}" class="w-full h-32 object-cover rounded">
                    </div>
                    <div class="md:w-2/4 md:pl-6 mb-4 md:mb-0">
                        <h3 class="text-lg font-bold chinese-text">${item.name}</h3>
                        <h3 class="text-lg font-bold thai-text hidden">${item.nameThai}</h3>
                        <p class="text-[#BF1A2F] font-bold mt-2">¥${item.price.toFixed(2)}</p>
                    </div>
                    <div class="md:w-1/4 flex items-center justify-center mb-4 md:mb-0">
                        <button class="decrease-quantity bg-gray-200 hover:bg-gray-300 w-8 h-8 rounded-l-md flex items-center justify-center" data-id="${item.id}">
                            <i class="fas fa-minus"></i>
                        </button>
                        <input type="number" class="cart-quantity w-12 h-8 border-t border-b text-center" value="${item.quantity}" min="1" data-id="${item.id}">
                        <button class="increase-quantity bg-gray-200 hover:bg-gray-300 w-8 h-8 rounded-r-md flex items-center justify-center" data-id="${item.id}">
                            <i class="fas fa-plus"></i>
                        </button>
                    </div>
                    <div class="md:w-1/4 flex items-center justify-center">
                        <button class="remove-item text-[#BF1A2F] hover:text-[#a01527] transition duration-300" data-id="${item.id}">
                            <i class="fas fa-trash-alt mr-1"></i>
                            <span class="chinese-text">删除</span>
                            <span class="thai-text hidden">ลบ</span>
                        </button>
                    </div>
                `;
                cartList.appendChild(cartItem);
            });
            
            // 更新结算信息
            updateCheckoutInfo();
            
            // 绑定购物车项目事件
            bindCartItemEvents();
        }
        
        // 绑定购物车项目事件
        function bindCartItemEvents() {
            // 减少数量按钮
            document.querySelectorAll('.decrease-quantity').forEach(btn => {
                btn.addEventListener('click', function() {
                    const productId = parseInt(this.getAttribute('data-id'));
                    const cartItem = cart.find(item => item.id === productId);
                    if (cartItem && cartItem.quantity > 1) {
                        cartItem.quantity--;
                        updateCartData();
                    }
                });
            });
            
            // 增加数量按钮
            document.querySelectorAll('.increase-quantity').forEach(btn => {
                btn.addEventListener('click', function() {
                    const productId = parseInt(this.getAttribute('data-id'));
                    const cartItem = cart.find(item => item.id === productId);
                    if (cartItem) {
                        cartItem.quantity++;
                        updateCartData();
                    }
                });
            });
            
            // 数量输入框
            document.querySelectorAll('.cart-quantity').forEach(input => {
                input.addEventListener('change', function() {
                    const productId = parseInt(this.getAttribute('data-id'));
                    const cartItem = cart.find(item => item.id === productId);
                    if (cartItem) {
                        let quantity = parseInt(this.value);
                        if (isNaN(quantity) || quantity < 1) {
                            quantity = 1;
                            this.value = 1;
                        }
                        cartItem.quantity = quantity;
                        updateCartData();
                    }
                });
            });
            
            // 删除按钮
            document.querySelectorAll('.remove-item').forEach(btn => {
                btn.addEventListener('click', function() {
                    const productId = parseInt(this.getAttribute('data-id'));
                    cart = cart.filter(item => item.id !== productId);
                    updateCartData();
                });
            });
        }
        
        // 更新购物车数据
        function updateCartData() {
            // 保存购物车数据
            localStorage.setItem('cart', JSON.stringify(cart));
            
            // 更新购物车计数
            updateCartCount();
            
            // 更新购物车UI
            updateCartUI();
        }
        
        // 更新结算信息
        function updateCheckoutInfo() {
            const subtotal = cart.reduce((total, item) => total + (item.price * item.quantity), 0);
            const shipping = subtotal > 0 ? 20.00 : 0;
            const total = subtotal + shipping;
            
            document.getElementById('subtotal').textContent = `¥${subtotal.toFixed(2)}`;
            document.getElementById('shipping').textContent = `¥${shipping.toFixed(2)}`;
            document.getElementById('total').textContent = `¥${total.toFixed(2)}`;
        }
        
        // 结算
        function checkout() {
            alert(currentLanguage === 'chinese' ? '感谢您的购买！订单已提交，我们将尽快为您发货。' : 'ขอบคุณสำหรับการซื้อ! คำสั่งซื้อถูกส่งแล้ว เราจะจัดส่งสินค้าให้คุณโดยเร็วที่สุด');
            
            // 清空购物车
            cart = [];
            localStorage.removeItem('cart');
            
            // 更新购物车计数
            updateCartCount();
            
            // 返回首页
            showPage('home-page');
        }
    </script>
</body>
</html>
