<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>طلب منتج العناية بالبشرة</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f9f9f9; margin: 0; padding: 20px; text-align: center; }
        .container { max-width: 500px; background: white; margin: 0 auto; padding: 20px; border-radius: 10px; box-shadow: 0px 0px 10px rgba(0,0,0,0.1); }
        img { max-width: 100%; border-radius: 8px; }
        h2 { color: #333; }
        .price-box { background: #e8f5e9; padding: 10px; border-radius: 5px; margin: 15px 0; font-size: 18px; font-weight: bold; color: #2e7d32; }
        input, select, button { width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #ccc; border-radius: 5px; box-sizing: border-box; font-size: 16px; }
        button { background-color: #e65100; color: white; border: none; font-weight: bold; cursor: pointer; }
        button:hover { background-color: #ef6c00; }
    </style>
</head>
<body>

<div class="container">
    <!-- صورة المنتج -->
    <img src="product.jpg" alt="منتج العناية بالبشرة">
    
    <h2>منتج العناية بالبشرة الأصلي</h2>
    <p>احصلي على بشرة صافية ومشرقة من أول إستعمال</p>

    <!-- سعر المنتج والتوصيل -->
    <div class="price-box">
        السعر: 3500 دج <br>
        <span id="shipping-cost">التوصيل مع ياليدين: اختر الولاية لحساب التوصيل</span>
    </div>

    <!-- إستمارة معلومات الزبون -->
    <form id="orderForm">
        <input type="text" id="fullName" placeholder="الاسم الكامل" required>
        <input type="tel" id="phoneNumber" placeholder="رقم الهاتف" required>
        
        <select id="wilaya" required onchange="updateShipping()">
            <option value="">اختر الولاية</option>
            <option value="أدرار" data-price="800">01 - أدرار (توصيل للمكتب: 800 دج)</option>
            <option value="البليدة" data-price="400">09 - البليدة (توصيل للمكتب: 400 دج)</option>
            <option value="الجزائر العاصمة" data-price="400">16 - الجزائر العاصمة (توصيل للمكتب: 400 دج)</option>
            <option value="وهران" data-price="500">31 - وهران (توصيل للمكتب: 500 دج)</option>
            <!-- يمكنك إضافة باقي الولايات هنا بنفس الطريقة -->
        </select>

        <input type="text" id="address" placeholder="البلدية أو مكتب ياليدين القريب منك" required>
        
        <button type="submit">إضغط هنا للطلب والدفع عند الاستلام</button>
    </form>
</div>

<script>
    function updateShipping() {
        var select = document.getElementById("wilaya");
        var selectedOption = select.options[select.selectedIndex];
        var price = selectedOption.getAttribute("data-price");
        var shippingBox = document.getElementById("shipping-cost");
        
        if(price) {
            shippingBox.innerHTML = "التوصيل مع ياليدين: " + price + " دج (إجمالي الطلب: " + (3500 + parseInt(price)) + " دج)";
        } else {
            shippingBox.innerHTML = "التوصيل مع ياليدين: اختر الولاية لحساب التوصيل";
        }
    }

    document.getElementById("orderForm").addEventListener("submit", function(e) {
        e.preventDefault();
        
        // جلب معلومات الزبون من الخانات
        var name = document.getElementById("fullName").value;
        var phone = document.getElementById("phoneNumber").value;
        var wilaya = document.getElementById("wilaya").value;
        var address = document.getElementById("address").value;
        
        // ضع رقم الواتساب الخاص بك هنا بالصيغة الدولية وبدون أصفار أو علامة + (مثال الرقم الجزائري: 213555xxxxxx)
        var myWhatsAppNumber = "213XXXXXXXXX"; 
        
        // صياغة الرسالة التي ستصلك على الواتساب
        var message = "مرحباً، أود طلب منتج العناية بالبشرة:\n\n" +
                      "👤 الاسم الكامل: " + name + "\n" +
                      "📞 رقم الهاتف: " + phone + "\n" +
                      "📍 الولاية: " + wilaya + "\n" +
                      "🏠 البلدية/المكتب: " + address + "\n\n" +
                      "يرجى تأكيد الطلب لشحنه عبر ياليدين.";
        
        // ترميز الرسالة لـ رابط الإنترنت
        var encodedMessage = encodeURIComponent(message);
        
        // تحويل الزبون إلى الواتساب مباشرة
        window.location.href = "https://wa.me/" + myWhatsAppNumber + "?text=" + encodedMessage;
    </script>

</body>
</html>
