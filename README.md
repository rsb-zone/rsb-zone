import os
import base64
from PIL import Image
import io

os.makedirs('generated', exist_ok=True)
os.makedirs('temp', exist_ok=True)

img_path = 'external/image_jUbS0p.png'
with Image.open(img_path) as im:
    # Crop around the character so it fits the 250x252 box nicely!
    w, h = im.size
    print(f"Original size: {w}x{h}")
    # Looking at the image, the character is in the middle vertically, roughly y from 0.20*h to 0.78*h
    top = int(h * 0.20)
    bottom = int(h * 0.78)
    cropped = im.crop((0, top, w, bottom))
    # Resize to 250x252 or slightly larger (e.g., 300x302) for crisp rendering and small file size
    cropped = cropped.resize((300, 302), Image.Resampling.LANCZOS)
    buf = io.BytesIO()
    cropped.convert('RGB').save(buf, format='JPEG', quality=85)
    b64_str = base64.b64encode(buf.getvalue()).decode('utf-8')

svg_template = f'''<svg width="850" height="320" viewBox="0 0 850 320" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#0d1117" />
      <stop offset="60%" stop-color="#131924" />
      <stop offset="100%" stop-color="#1b1418" />
    </linearGradient>

    <clipPath id="charClip">
      <rect x="558" y="34" width="250" height="252" rx="12" />
    </clipPath>
  </defs>

  <style>
    .bg-card {{ fill: url(#bgGrad); stroke: #ff6b00; stroke-width: 1.5; }}
    .terminal-text {{ font-family: 'Courier New', Courier, monospace; font-size: 13px; fill: #3fb950; }}
    .hi-text {{ font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; font-size: 16px; fill: #c9d1d9; font-weight: 600; }}
    .name-text {{ font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; font-size: 34px; fill: #ff6b00; font-weight: 800; letter-spacing: 0.4px; }}
    .role-text {{ font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; font-size: 13.5px; fill: #58a6ff; font-weight: 600; }}
    .bio-text {{ font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; font-size: 13px; fill: #8b949e; }}
    .stat-box {{ fill: #161b22; stroke: #30363d; stroke-width: 1; }}
    .stat-num {{ font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; font-size: 16px; fill: #ff6b00; font-weight: bold; }}
    .stat-label {{ font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; font-size: 11px; fill: #8b949e; }}

    @keyframes float {{
      0%, 100% {{ transform: translateY(0px); }}
      50% {{ transform: translateY(-8px); }}
    }}
    .ninja-char {{
      animation: float 3s ease-in-out infinite;
    }}
  </style>

  <rect x="2" y="2" width="846" height="316" rx="16" class="bg-card" />

  <text x="35" y="45" class="terminal-text">nodi@dev:~$ whoami --profile</text>
  <text x="35" y="80" class="hi-text">Hi, I'm</text>
  <text x="35" y="120" class="name-text">Rezuana Sultana Nodi</text>

  <text x="35" y="148" class="role-text">Web Developer • Data &amp; IT Enthusiast • Cybersecurity Learner</text>

  <text x="35" y="176" class="bio-text">Turning creative ideas into clean code, interactive web experiences,</text>
  <text x="35" y="194" class="bio-text">and practical tech solutions — one commit at a time.</text>

  <g transform="translate(35, 218)">
    <rect width="122" height="50" rx="8" class="stat-box" />
    <text x="15" y="22" class="stat-num">15+</text>
    <text x="15" y="38" class="stat-label">Projects Built</text>

    <rect x="134" width="122" height="50" rx="8" class="stat-box" />
    <text x="149" y="22" class="stat-num">100%</text>
    <text x="149" y="38" class="stat-label">Ninja Focus</text>

    <rect x="268" width="132" height="50" rx="8" class="stat-box" />
    <text x="283" y="22" class="stat-num">24/7</text>
    <text x="283" y="38" class="stat-label">Learning Mode</text>
  </g>

  <circle cx="40" cy="292" r="4" fill="#3fb950" />
  <text x="52" y="296" class="bio-text">Always building • Always leveling up • Believe it!</text>

  <g clip-path="url(#charClip)">
    <image href="data:image/jpeg;base64,{b64_str}" x="558" y="34" width="250" height="252" preserveAspectRatio="xMidYMid slice" class="ninja-char" />
  </g>

  <path d="M 552 44 L 552 28 L 568 28" fill="none" stroke="#ff6b00" stroke-width="2" />
  <path d="M 798 28 L 814 28 L 814 44" fill="none" stroke="#ff6b00" stroke-width="2" />
  <path d="M 552 276 L 552 292 L 568 292" fill="none" stroke="#ff6b00" stroke-width="2" />
  <path d="M 798 292 L 814 292 L 814 276" fill="none" stroke="#ff6b00" stroke-width="2" />
</svg>'''

with open('generated/nodi-profile-card.svg', 'w', encoding='utf-8') as f:
    f.write(svg_template)

print("Saved successfully! File size:", os.path.getsize('generated/nodi-profile-card.svg'))

# 💫 About Me:
👩‍💻 I’m a student taking my first steps into Web & App Development, Python, and AI<br>🔭 I’m currently working on beginner-friendly web apps, simple mobile apps, and small Python scripts<br>👯 I’m looking to collaborate on beginner-level open-source projects and study groups<br>🤝 I’m looking for help with writing cleaner code, debugging, and understanding Git & GitHub<br>🌱 I’m currently learning Python fundamentals, frontend web development, and AI basics<br>💬 Ask me about what I'm currently learning or let's learn together!<br>⚡ Fun fact: I get super excited every time my code runs without errors on the first try!<br>


## 🌐 Socials:
[![Facebook](https://img.shields.io/badge/Facebook-%231877F2.svg?logo=Facebook&logoColor=white)](https://facebook.com/imaya.trisha.3) [![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://instagram.com/thereinayatrishanodi ) [![Pinterest](https://img.shields.io/badge/Pinterest-%23E60023.svg?logo=Pinterest&logoColor=white)](https://pinterest.com/rsnnodi) [![TikTok](https://img.shields.io/badge/TikTok-%23000000.svg?logo=TikTok&logoColor=white)](https://tiktok.com/@thereinayatrishanodi2) [![Twitch](https://img.shields.io/badge/Twitch-%239146FF.svg?logo=Twitch&logoColor=white)](https://twitch.tv/nodi420w) [![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?logo=YouTube&logoColor=white)](https://youtube.com/@inayatrishanodi6294 ) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:rsnnodi989@gmail.com) 

# 💻 Tech Stack:
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white) ![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white) ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white) ![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) ![Julia](https://img.shields.io/badge/-Julia-9558B2?style=for-the-badge&logo=julia&logoColor=white) ![Windows Terminal](https://img.shields.io/badge/Windows%20Terminal-%234D4D4D.svg?style=for-the-badge&logo=windows-terminal&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=Cloudflare&logoColor=white) ![Netlify](https://img.shields.io/badge/netlify-%23000000.svg?style=for-the-badge&logo=netlify&logoColor=#00C7B7) ![OpenStack](https://img.shields.io/badge/Openstack-%23f01742.svg?style=for-the-badge&logo=openstack&logoColor=white) ![nVIDIA](https://img.shields.io/badge/cuda-000000.svg?style=for-the-badge&logo=nVIDIA&logoColor=green) ![Chart.js](https://img.shields.io/badge/chart.js-F5788D.svg?style=for-the-badge&logo=chart.js&logoColor=white) ![Bootstrap](https://img.shields.io/badge/bootstrap-%238511FA.svg?style=for-the-badge&logo=bootstrap&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi) ![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=for-the-badge&logo=Flutter&logoColor=white) ![Framework7](https://img.shields.io/badge/framework7-%23EE350F.svg?style=for-the-badge&logo=framework7&logoColor=white) ![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white) ![WebGL](https://img.shields.io/badge/WebGL-990000?logo=webgl&logoColor=white&style=for-the-badge) ![Web3.js](https://img.shields.io/badge/web3.js-F16822?style=for-the-badge&logo=web3.js&logoColor=white) ![Canva](https://img.shields.io/badge/Canva-%2300C4CC.svg?style=for-the-badge&logo=Canva&logoColor=white) ![Realm](https://img.shields.io/badge/Realm-39477F?style=for-the-badge&logo=realm&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) ![MicrosoftSQLServer](https://img.shields.io/badge/Microsoft%20SQL%20Server-CC2927?style=for-the-badge&logo=microsoft%20sql%20server&logoColor=white) ![Code-Igniter](https://img.shields.io/badge/CodeIgniter-%23EF4223.svg?style=for-the-badge&logo=codeIgniter&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Mocha](https://img.shields.io/badge/-mocha-%238D6748?style=for-the-badge&logo=mocha&logoColor=white) ![Cypress](https://img.shields.io/badge/-cypress-%23E5E5E5?style=for-the-badge&logo=cypress&logoColor=058a5e) ![Jasmine](https://img.shields.io/badge/-Jasmine-%238A4182?style=for-the-badge&logo=Jasmine&logoColor=white) ![Playwright](https://img.shields.io/badge/-playwright-%232EAD33?style=for-the-badge&logo=playwright&logoColor=white) ![Jest](https://img.shields.io/badge/-jest-%23C21325?style=for-the-badge&logo=jest&logoColor=white) ![Meta](https://img.shields.io/badge/Meta-%230467DF.svg?style=for-the-badge&logo=Meta&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![OpenAPI Specification](https://img.shields.io/badge/openapiinitiative-%23000000.svg?style=for-the-badge&logo=openapiinitiative&logoColor=white)
# 📊 GitHub Stats:
![](https://github-readme-stats.shion.dev/api?username=rsb-zone&theme=dark&hide_border=false&include_all_commits=false&count_private=false)<br/>
![](https://streak-stats.demolab.com/?user=rsb-zone&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.shion.dev/api/top-langs/?username=rsb-zone&theme=dark&hide_border=false&include_all_commits=false&count_private=false&layout=compact)

---
[![](https://komarev.com/ghpvc/?username=rsb-zone&icon=0&color=0)](https://visitcount.itsvg.in)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->## Hi there 👋

<!--
**rsb-zone/rsb-zone** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
## 🏆 Certifications:
<img width="500" height="350" alt="DOC-20261130-WA0000" src="https://github.com/user-attachments/assets/504a113f-b97c-40ac-b5bd-ce0f82de5f01" />
<img width="500" alt="Certificate" src="https://github.com/user-attachments/assets/c8dbaeca-0773-4a2e-b8fe-5b24e46c9cf2" />
