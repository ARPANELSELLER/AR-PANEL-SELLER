<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AR PANEL SELLER</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #0c0c0c 0%, #1a1a2e 100%);
            color: white;
            min-height: 100vh;
        }

        /* 3D মডেল সেকশন */
        .model-section {
            height: 60vh;
            position: relative;
            overflow: hidden;
        }

        #3d-container {
            width: 100%;
            height: 100%;
            position: absolute;
            top: 0;
            left: 0;
        }

        .model-controls {
            position: absolute;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(0,0,0,0.7);
            padding: 10px 20px;
            border-radius: 20px;
            display: flex;
            gap: 10px;
            z-index: 100;
            border: 2px solid #ff0000;
        }

        .model-btn {
            background: #ff0000;
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
            transition: 0.3s;
        }

        .model-btn:hover {
            background: #cc0000;
            transform: scale(1.05);
        }

        /* হেডার */
        .header {
            background: linear-gradient(rgba(0,0,0,0.9), rgba(0,0,0,0.7));
            padding: 20px;
            text-align: center;
            border-bottom: 3px solid #ff0000;
        }

        .header h1 {
            color: #ff0000;
            font-size: 2.5rem;
            text-shadow: 0 0 15px rgba(255,0,0,0.5);
            margin-bottom: 10px;
        }

        .header p {
            color: #ffcc00;
            font-size: 1.1rem;
        }

        .nagad-notice {
            background: rgba(0, 123, 255, 0.2);
            border: 2px solid #007bff;
            padding: 10px;
            margin: 20px auto;
            border-radius: 10px;
            max-width: 800px;
            text-align: center;
        }

        .nagad-notice h3 {
            color: #007bff;
            margin-bottom: 5px;
        }

        /* প্রোডাক্ট সেকশন */
        .products-section {
            padding: 30px 20px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            color: #ff9900;
            font-size: 2rem;
            margin-bottom: 30px;
            text-shadow: 0 0 10px rgba(255,153,0,0.3);
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }

        .product-card {
            background: linear-gradient(145deg, #1a1a1a, #222222);
            border: 2px solid #333;
            border-radius: 15px;
            padding: 20px;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .product-card:hover {
            transform: translateY(-10px);
            border-color: #ff0000;
            box-shadow: 0 10px 25px rgba(255,0,0,0.2);
        }

        .product-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: linear-gradient(90deg, #ff0000, #ff9900);
        }

        .product-title {
            color: #ffcc00;
            font-size: 1.3rem;
            margin-bottom: 10px;
            border-bottom: 1px solid #444;
            padding-bottom: 8px;
        }

        .product-price {
            color: #00ff00;
            font-size: 2rem;
            font-weight: bold;
            margin: 15px 0;
            text-shadow: 0 0 10px rgba(0,255,0,0.3);
        }

        .product-desc {
            color: #aaa;
            font-size: 0.9rem;
            margin-bottom: 20px;
            line-height: 1.4;
        }

        .select-btn {
            background: linear-gradient(45deg, #ff0000, #ff6600);
            color: white;
            border: none;
            width: 100%;
            padding: 12px;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
        }

        .select-btn:hover {
            background: linear-gradient(45deg, #cc0000, #cc5500);
            letter-spacing: 1px;
        }

        /* পেমেন্ট সেকশন */
        .payment-section {
            background: rgba(0,0,0,0.8);
            padding: 30px;
            border-radius: 15px;
            border: 2px solid #ffcc00;
            max-width: 800px;
            margin: 30px auto;
        }

        .payment-form {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .form-group label {
            color: #ffcc00;
            font-weight: bold;
        }

        .form-group select,
        .form-group input {
            padding: 12px;
            border-radius: 8px;
            border: 2px solid #444;
            background: #222;
            color: white;
            font-size: 1rem;
        }

        .form-group select:focus,
        .form-group input:focus {
            border-color: #ff0000;
            outline: none;
        }

        .submit-btn {
            background: linear-gradient(45deg, #00cc00, #00ff00);
            color: white;
            border: none;
            padding: 15px;
            border-radius: 8px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
            margin-top: 10px;
        }

        .submit-btn:hover {
            background: linear-gradient(45deg, #009900, #00cc00);
            transform: scale(1.02);
        }

        .payment-info {
            background: rgba(0, 123, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
            margin-top: 20px;
            text-align: center;
            border: 1px solid #007bff;
        }

        /* কন্টাক্ট */
        .contact-section {
            text-align: center;
            padding: 30px 20px;
            background: rgba(0,0,0,0.5);
            margin-top: 40px;
        }

        .contact-buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
            margin-top: 20px;
        }

        .contact-btn {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            padding: 12px 25px;
            border-radius: 25px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        .whatsapp {
            background: #25D366;
            color: white;
        }

        .telegram {
            background: #0088cc;
            color: white;
        }

        .youtube {
            background: #ff0000;
            color: white;
        }

        .contact-btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }

        /* মেসেজ বক্স */
        .message-box {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(0,0,0,0.95);
            padding: 30px;
            border-radius: 15px;
            border: 3px solid #00ff00;
            z-index: 1000;
            display: none;
            max-width: 400px;
            width: 90%;
            text-align: center;
        }

        .message-box.show {
            display: block;
            animation: popup 0.3s ease;
        }

        @keyframes popup {
            from {
                opacity: 0;
                transform: translate(-50%, -50%) scale(0.8);
            }
            to {
                opacity: 1;
                transform: translate(-50%, -50%) scale(1);
            }
        }

        /* ফুটার */
        footer {
            text-align: center;
            padding: 20px;
            background: rgba(0,0,0,0.8);
            margin-top: 40px;
            border-top: 1px solid #444;
        }

        /* রেস্পন্সিভ */
        @media (max-width: 768px) {
            .products-grid {
                grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            }
            
            .model-controls {
                flex-wrap: wrap;
                justify-content: center;
            }
            
            .header h1 {
                font-size: 1.8rem;
            }
        }
    </style>
    <!-- Three.js লাইব্রেরি -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>
    <!-- হেডার -->
    <div class="header">
        <h1>AR PANEL SELLER</h1>
        <p>ফ্রি ফায়ারের সব ধরনের প্রিমিয়াম প্যানেল পাওয়া জায়</p>
        
        <div class="nagad-notice">
            <h3>⚠️ শুধুমাত্র নগদে সেন্টমানি করবেন</h3>
            <p>সেন্টমানি করবেন</p>
            <p style="color: #eaeaff; font-weight: bold;">নগদ নম্বর: 01315531238</p>
        </div>
    </div>

    <!-- প্রোডাক্ট লিস্টিং (৭-৮টি আইটেম) -->
    <div class="products-section">
        <h2 class="section-title">PANEL LEST</h2></h2>
        
        <div class="products-grid">
            <!-- ৭টি প্যানেল -->
            <div class="product-card">
                <h3 class="product-title">Android</h3>
                                <p classAndroid ="product-desc">Hadshot
                                / Location </p>
                <div class="product-price">৳ 400</div>
                <button class="select-btn" onclick="selectProduct('Android', '400')">সিলেক্ট করুন</button>
            </div>

            <div class="product-card">
                <h3 class="product-title">Android / Ios</h3>
                <p class="product-desc">Headshot / Location</p>
                <div class="product-price">৳ 600</div>
                <button class="select-btn" onclick="selectProduct('Android / Ios', '600')">সিলেক্ট করুন</button>
            </div>

            <div class="product-card">
                <h3 class="product-title">Android / Ios</h3>
                <p class="product-desc">Full Edition </p>
                <div class="product-price">৳ 1,100</div>
                <button class="select-btn" onclick="selectProduct('Android / Ios', '1,100')">সিলেক্ট করুন</button>
            </div>

            <div class="product-card">
                <h3 class="product-title">Android / Ios</h3>
                <p class="product-desc">Full Panel Edition </p>
                <div class="product-price">৳ 1,600</div>
                <button class="select-btn" onclick="selectProduct('Android / Ios', '1,600')">সিলেক্ট করুন</button>
            </div>

            <div class="product-card">
                <h3 class="product-title">Android / Ios /PC</h3>
                <p class="product-desc">Stemar Panel Full Edition </p>
                <div class="product-price">৳ 2,500</div>
                <button class="select-btn" onclick="selectProduct('Android / Ios / PC', '2,500')">সিলেক্ট করুন</button>
            </div>

            <div class="product-card">
                <h3 class="product-title">Android / Ios/ PC</h3>
                <p class="product-desc">Stemar Panel Full Edition </p>
                <div class="product-price">৳ 4,000</div>
                <button class="select-btn" onclick="selectProduct('Android / Ios / PC, '4,000')">সিলেক্ট করুন</button>
            </div>

            <div class="product-card">
                <h3 class="product-title">Android / Ios /PC</h3>
                <p class="product-desc">আপনি পেনেল ব্রিকি করতে পারবেন </p>
                <div class="product-price">৳ 12,000</div>
                <button class="select-btn" onclick="selectProduct('Android / Ios /PC', '12,000')">সিলেক্ট করুন</button>
            </div>
        </div>

        <!-- কাস্টম সার্ভিস -->
        <div style="background: rgba(255,153,0,0.1); padding: 20px; border-radius: 10px; margin: 30px 0; text-align: center;">
            <h3 style="color: #eaeaff;">✨ কাস্টম প্যানেল সার্ভিস ✨</h3>
            <p style="color: #8fff00;">আপনার নাম/লোগো দিয়ে প্যানেল কাস্টমাইজ করে বানিয়ে নিতে পারবেন । দাম আলোচনা সাপেক্ষ।</p>
        </div>
    </div>

    <!-- পেমেন্ট সেকশন -->
    <div class="payment-section">
        <h2 class="section-title">পেমেন্ট করুন</h2>
        
        <div class="payment-form">
            <div class="form-group">
                <label for="productSelect">প্যানেল সিলেক্ট করুন:</label>
                <select id="productSelect">
                    <option value="">-- প্যানেল বাছাই করুন --</option>
                    <option value="Headshot / Location - ৳400">Android - ৳400</option>
                    <option value=" - ৳600">Android / Ios - ৳600</option>
                    <option value="প্রিমিয়াম প্যানেল - ৳1,100">Android / Ios - ৳1,100</option>
                    <option value="গোল্ড প্যানেল - ৳1,600">Android / Ios- ৳1,600</option>
                    <option value="ডায়মন্ড প্যানেল - ৳2,500">Android / Ios /PC - ৳2,500</option>
                    <option value="ভিআইপি প্যানেল - ৳4,000">Android / Ios /PC - ৳4,000</option>
                    <option value="আল্টিমেট প্যানেল - ৳12,000">Android / Ios /PC - ৳12,000</option>
                </select>
            </div>

            <div class="form-group">
                <label for="trxId">নগদ ট্রানজেকশন আইডি:</label>
                <input type="text" id="trxId" placeholder="NAGAD-TRX-123456" required>
            </div>

            <button class="submit-btn" onclick="processPayment()">
                ✅ পেমেন্ট ভেরিফাই করুন
            </button>
        </div>

        <div class="payment-info">
            <h3 style="color: #007bff;">পেমেন্ট তথ্য</h3>
            <p><strong>নগদ নম্বর:</strong> <span style="color: #00ff00;">01315531238</span></p>
            <p><strong>নাম:</strong> AR PANEL SELLER</p>
            <p><strong>মনে রাখবেন:</strong> টাকা পাঠানোর পর ট্রানজেকশন আইডি অবশ্যই দিন</p>
            <p style="color: #f8ff00;"><strong>বিকাশ/রকেটে পেমেন্ট গ্রহণযোগ্য নয়</strong></p>
        </div>
    </div>

    <!-- কন্টাক্ট -->
    <div class="contact-section">
        <h2 style="color: #00ff03;">যোগাযোগ</h2>
        <p style="color: #ccc;">অর্ডার বা যেকোনো সমস্যায় সরাসরি WhatsApp এ মেসেজ দিন</p>
        
        <div class="contact-buttons">
            <a href="https://wa.me/8801315531238" class="contact-btn whatsapp" target="_blank">
                <span>📱 WhatsApp</span>
            </a>
            <a href="https://t.me/developerxroni" class="contact-btn telegram" target="_blank">
                <span>📢 Telegram</span>
            </a>
            <a href="https://www.youtube.com/@Developerxroni" class="contact-btn youtube" target="_blank">
                <span>🎥 YouTube</span>
            </a>
        </div>
        
        <p style="margin-top: 20px; color: #ff6666;">
            <strong>সতর্কতা:</strong> শুধুমাত্র উপরে দেওয়া নাম্বারে পেমেন্ট করুন। অন্য কোথাও পেমেন্ট করলে আমরা দায়ী নই।
        </p>
    </div>

    <!-- মেসেজ বক্স -->
    <div id="messageBox" class="message-box">
        <h3 id="messageTitle" style="color: #00ff00; margin-bottom: 15px;"></h3>
        <p id="messageText" style="margin-bottom: 20px;"></p>
        <button class="model-btn" onclick="closeMessage()">OK</button>
    </div>

    <!-- ফুটার -->
    <footer>
        <p>© 2024 AR PANEL SELLER. All Rights Reserved.</p>
        <p style="margin-top: 10px; font-size: 0.9rem; color: #aaa;">DECELOPER RONI </p>
    </footer>

    <!-- 3D মডেল স্ক্রিপ্ট -->
    <script>
        // 3D মডেল ভেরিয়েবল
        let scene, camera, renderer, model;
        let isAnimating = true;
        let currentModelType = 'robot';
        let colors = ['#ff0000', '#00ff00', '#0000ff', '#ff9900', '#ff00ff'];
        let currentColorIndex = 0;

        // 3D মডেল ইনিশিয়ালাইজেশন
        function init3D() {
            // সিন তৈরি
            scene = new THREE.Scene();
            scene.background = new THREE.Color(0x0a0a0a);

            // ক্যামেরা
            camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
            camera.position.set(0, 2, 5);

            // রেন্ডারার
            renderer = new THREE.WebGLRenderer({ antialias: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.shadowMap.enabled = true;             document.getElementById('3d-container').appendChild(renderer.domElement);
            // লাইট
            const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
            scene.add(ambientLight);

            const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
            directionalLight.position.set(5, 10, 5);
            directionalLight.castShadow = true;
            scene.add(directionalLight);

            // মডেল তৈরি
            createModel(currentModelType);

            // অ্যানিমেশন শুরু
            animate();
        }

        // মডেল তৈরি
        function createModel(type) {
            // পুরাতন মডেল রিমুভ
            if (model) {
                scene.remove(model);
                model = null;
            }

            model = new THREE.Group();

            if (type === 'robot') {
                createRobot();
            } else if (type === 'gun') {
                createGun();
            } else if (type === 'character') {
                createCharacter();
            }

            scene.add(model);
        }

        // রোবট তৈরি
        function createRobot() {
            // বডি
            const bodyGeometry = new THREE.BoxGeometry(1, 1.5, 0.5);
            const bodyMaterial = new THREE.MeshPhongMaterial({ 
                color: colors[currentColorIndex],
                shininess: 100 
            });
            const body = new THREE.Mesh(bodyGeometry, bodyMaterial);
            body.castShadow = true;
            model.add(body);

            // হেড
            const headGeometry = new THREE.SphereGeometry(0.4, 16, 16);
            const headMaterial = new THREE.MeshPhongMaterial({ 
                color: 0x444444,
                shininess: 50 
            });
            const head = new THREE.Mesh(headGeometry, headMaterial);
            head.position.y = 1.2;
            head.castShadow = true;
            model.add(head);

            // চোখ
            const eyeGeometry = new THREE.SphereGeometry(0.1, 8, 8);
            const eyeMaterial = new THREE.MeshBasicMaterial({ color: 0x00ffff });
            
            const leftEye = new THREE.Mesh(eyeGeometry, eyeMaterial);
            leftEye.position.set(-0.15, 1.25, 0.35);
            model.add(leftEye);
            
            const rightEye = new THREE.Mesh(eyeGeometry, eyeMaterial);
            rightEye.position.set(0.15, 1.25, 0.35);
            model.add(rightEye);

            // বাহু
            const armGeometry = new THREE.BoxGeometry(0.2, 1, 0.2);
            const armMaterial = new THREE.MeshPhongMaterial({ color: 0x666666 });
            
            const leftArm = new THREE.Mesh(armGeometry, armMaterial);
            leftArm.position.set(-0.7, 0.3, 0);
            model.add(leftArm);
            
            const rightArm = new THREE.Mesh(armGeometry, armMaterial);
            rightArm.position.set(0.7, 0.3, 0);
            model.add(rightArm);

            // পা
            const legGeometry = new THREE.BoxGeometry(0.25, 1, 0.25);
            const legMaterial = new THREE.MeshPhongMaterial({ color: 0x333333 });
            
            const leftLeg = new THREE.Mesh(legGeometry, legMaterial);
            leftLeg.position.set(-0.3, -1.2, 0);
            model.add(leftLeg);
            
            const rightLeg = new THREE.Mesh(legGeometry, legMaterial);
            rightLeg.position.set(0.3, -1.2, 0);
            model.add(rightLeg);
        }

        // গান তৈরি
        function createGun() {
            const gunMaterial = new THREE.MeshPhongMaterial({ 
                color: colors[currentColorIndex],
                shininess: 100 
            });

            // বডি
            const bodyGeometry = new THREE.BoxGeometry(2, 0.3, 0.5);
            const body = new THREE.Mesh(bodyGeometry, gunMaterial);
            model.add(body);

            // ব্যারেল
            const barrelGeometry = new THREE.CylinderGeometry(0.1, 0.1, 1.5, 16);
            const barrel = new THREE.Mesh(barrelGeometry, gunMaterial);
            barrel.rotation.z = Math.PI / 2;
            barrel.position.x = 1.5;
            model.add(barrel);

            // হ্যান্ডেল
            const handleGeometry = new THREE.BoxGeometry(0.5, 0.8, 0.3);
            const handle = new THREE.Mesh(handleGeometry, gunMaterial);
            handle.position.set(-0.5, -0.4, 0);
            model.add(handle);
        }

        // ক্যারেক্টার তৈরি
        function createCharacter() {
            // বডি
            const bodyGeometry = new THREE.BoxGeometry(1, 1.5, 0.5);
            const bodyMaterial = new THREE.MeshPhongMaterial({ 
                color: colors[currentColorIndex],
                shininess: 50 
            });
            const body = new THREE.Mesh(bodyGeometry, bodyMaterial);
            model.add(body);

            // হেড
            const headGeometry = new THREE.SphereGeometry(0.4, 16, 16);
            const headMaterial = new THREE.MeshPhongMaterial({ 
                color: 0xffcc99,
                shininess: 30 
            });
            const head = new THREE.Mesh(headGeometry, headMaterial);
            head.position.y = 1.2;
            model.add(head);

            // হেলমেট
            const helmetGeometry = new THREE.SphereGeometry(0.45, 16, 16);
            const helmetMaterial = new THREE.MeshPhongMaterial({ 
                color: 0xff0000,
                transparent: true,
                opacity: 0.3 
            });
            const helmet = new THREE.Mesh(helmetGeometry, helmetMaterial);
            helmet.position.y = 1.2;
            model.add(helmet);
        }

        // অ্যানিমেশন
        function animate() {
            requestAnimationFrame(animate);

            if (model && isAnimating) {
                model.rotation.y += 0.01;
                
                // রোবটের বাহু নড়ানো
                if (currentModelType === 'robot' && model.children.length > 0) {
                    const leftArm = model.children[3];
                    const rightArm = model.children[4];
                    
                    if (leftArm && rightArm) {
                        leftArm.rotation.x = Math.sin(Date.now() * 0.003) * 0.5;
                        rightArm.rotation.x = Math.sin(Date.now() * 0.003 + Math.PI) * 0.5;
                    }
                }
            }

            renderer.render(scene, camera);
        }

        // মডেল পরিবর্তন
        function changeModel(type) {
            currentModelType = type;
            createModel(type);
        }

        // অ্যানিমেশন টগল
        function toggleAnimation() {
            isAnimating = !isAnimating;
            showMessage(isAnimating ? 'অ্যানিমেশন চালু হয়েছে' : 'অ্যানিমেশন বন্ধ হয়েছে', 'info');
        }

        // রং পরিবর্তন
        function changeColor() {
            currentColorIndex = (currentColorIndex + 1) % colors.length;
            createModel(currentModelType);
        }

        // রিসাইজ হ্যান্ডলার
        window.addEventListener('resize', function() {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        // ওয়েবসাইট ফাংশনালিটি
        function selectProduct(name, price) {
            document.getElementById('productSelect').value = `${name} - ৳${price}`;
            showMessage(`${name} সিলেক্টেড হয়েছে!`, 'success');
            
            // পেমেন্ট সেকশনে স্ক্রল
            document.querySelector('.payment-section').scrollIntoView({
                behavior: 'smooth'
            });
        }

        function processPayment() {
            const product = document.getElementById('productSelect').value;
            const trxId = document.getElementById('trxId').value.trim();

            if (!product) {
                showMessage('দয়া করে একটি প্যানেল সিলেক্ট করুন', 'error');
                return;
            }

            if (!trxId) {
                showMessage('দয়া করে ট্রানজেকশন আইডি দিন', 'error');
                return;
            }

            // WhatsApp মেসেজ তৈরি
            const message = `নতুন অর্ডার:\n\nপণ্য: ${product}\nট্রানজেকশন আইডি: ${trxId}\n\nঅর্ডারটি কনফার্ম করুন।`;
            const whatsappURL = `https://wa.me/8801315531238?text=${encodeURIComponent(message)}`;
            
            // WhatsApp ওপেন
            window.open(whatsappURL, '_blank');
            
            showMessage('আপনার অর্ডার WhatsApp এ পাঠানো হয়েছে!', 'success');
            
            // ফর্ম রিসেট
            document.getElementById('trxId').value = '';
        }

        function showMessage(text, type) {
            const messageBox = document.getElementById('messageBox');
            const messageTitle = document.getElementById('messageTitle');
            const messageText = document.getElementById('messageText');
            
            if (type === 'error') {
                messageTitle.textContent = '❌ ত্রুটি';
                messageTitle.style.color = '#ff0000';
            } else if (type === 'success') {
                messageTitle.textContent = '✅ সফল হয়েছে';
                messageTitle.style.color = '#00ff00';
            } else {
                messageTitle.textContent = 'ℹ️ তথ্য';
                messageTitle.style.color = '#ffff00';
            }
            
            messageText.textContent = text;
            messageBox.classList.add('show');
            
            // 5 সেকেন্ড পর অটো ক্লোজ
            setTimeout(() => {
                if (messageBox.classList.contains('show')) {
                    messageBox.classList.remove('show');
                }
            }, 5000);
        }

        function closeMessage() {
            document.getElementById('messageBox').classList.remove('show');
        }

        // পেজ লোড হলে 3D ইনিশিয়ালাইজ
        window.onload = function() {
            init3D();
        };
    </script>
</body>
</html>
