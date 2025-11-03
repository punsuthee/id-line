<!DOCTYPE html>
<html>
<head>
  <title>Get My LINE ID</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://static.line-scdn.net/liff/edge/2/sdk.js"></script>
</head>
<body>

  <h1>Your User ID is:</h1>
  <h3 id="userId">Loading...</h3>

  <script>
    // 2. ฟังก์ชันสำหรับเริ่ม LIFF
    async function main() {
      // ใส่ LIFF ID ของคุณที่ได้จากข้อ 1 (ไม่ใช่ LIFF URL นะครับ)
      await liff.init({ liffId: "YOUR_LIFF_ID_HERE" }); 

      if (!liff.isLoggedIn()) {
        // ถ้ายังไม่ login ให้ login
        liff.login();
      } else {
        // 3. ดึง Profile
        const profile = await liff.getProfile();

        // 4. แสดงผล User ID
        document.getElementById("userId").innerText = profile.userId;

        // หรือจะให้มันแจ้งเตือนเลยก็ได้
        // alert("Your User ID is: " + profile.userId);
      }
    }

    main();
  </script>
</body>
</html>
