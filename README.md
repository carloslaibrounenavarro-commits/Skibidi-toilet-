<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JPG Lag Machine</title>

  <style>
    body {
      margin: 0;
      overflow: hidden;
      background: black;
    }

    .spam-img {
      position: absolute;
      width: 120px;
      height: 120px;
      pointer-events: none;
    }

    #counter {
      position: fixed;
      top: 10px;
      left: 10px;
      color: white;
      font-size: 20px;
      font-family: Arial;
      z-index: 9999;
    }
  </style>
</head>
<body>

<div id="counter">Images: 0</div>

<script>
  // PUT THE JPG HERE
  const imageSource = "https://i.postimg.cc/NG43Fbk7/MV5BMzgz-Mz-Y2Mm-Mt-MWNk-Ny00Zj-Vk-LWIx-OWUt-ZDJj-ODNm-Y2Iy-OWFi-Xk-Ey-Xk-Fqc-Gc-V1-FMjpg-UX1000.jpg";

  let imageCount = 0;

  function spamImages() {

    for (let i = 0; i < 20; i++) {

      const img = document.createElement("img");

      img.src = imageSource;
      img.className = "spam-img";

      // Random position
      img.style.left = Math.random() * window.innerWidth + "px";
      img.style.top = Math.random() * window.innerHeight + "px";

      // Random size
      const size = Math.random() * 200 + 50;
      img.style.width = size + "px";
      img.style.height = size + "px";

      // Random rotation
      img.style.transform =
        `rotate(${Math.random() * 360}deg)`;

      document.body.appendChild(img);

      imageCount++;
    }

    document.getElementById("counter").innerText =
      "Images: " + imageCount;
  }

  // FAST SPAWN
  setInterval(spamImages, 15);

</script>

</body>
</html>
