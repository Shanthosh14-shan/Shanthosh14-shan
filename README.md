<!-- ==================== PROFILE BANNER ==================== -->

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,50:EF93C4,100:FF69B4&height=250&section=header&text=FULL%20STACK%20DEVELOPER&fontSize=38&fontColor=1A1B27&fontAlignY=40&animation=fadeIn">
    <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,50:EF93C4,100:FF69B4&height=250&section=header&text=FULL%20STACK%20DEVELOPER&fontSize=38&fontColor=6D3152&fontAlignY=40&animation=fadeIn">
    <img width="100%" alt="Profile Banner" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24,25,30&height=250&section=header&text=FULL%20STACK%20DEVELOPER&fontSize=38&fontColor=FFFFFF&fontAlignY=40&animation=fadeIn">
  </picture>
</div>

<br>

<!-- ==================== INTRODUCTION ==================== -->

<div align="center">

# Hey there, I'm SHANTHOSH KUMAR R 👋

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&duration=3000&pause=1000&color=E75480&center=true&vCenter=true&width=650&lines=Full+Stack+Developer;Frontend+%26+Backend+Developer;Passionate+About+Technology;Always+Learning+Something+New!&repeat=true&random=false" alt="Typing SVG" />
</p>

<br>

[![Followers](https://img.shields.io/github/followers/Shanthosh14-shan?label=Followers&style=for-the-badge&color=EF93C4&labelColor=1A1B27)](https://github.com/Shanthosh14-shan?tab=followers)
[![Stars](https://img.shields.io/github/stars/Shanthosh14-shan?label=Stars&style=for-the-badge&color=F8BBD0&labelColor=1A1B27)](https://github.com/Shanthosh14-shan?tab=repositories)
![Profile Views](https://komarev.com/ghpvc/?username=Shanthosh14-shan&style=for-the-badge&color=FF69B4&label=PROFILE+VIEWS)

<br><br>

✨ *Turning ideas into reality through code.* ✨

</div>

---

<!-- ==================== ABOUT ME ==================== -->

<h2 align="center">💗 About Me</h2>

<table>
<tr>
<td width="65%" valign="middle">

### Hello, World! 🌸

I'm **SHANTHOSH KUMAR R**, a passionate **FULL STACK DEVELOPER** from CHENNAI.

- 🎓 Currently studying **B.E COMPUTER SCIENCE ENGINEERING**
- 💻 Interested in **Web Development, UI/UX, Backend Development**
- 🌱 Currently learning **React.js, Node.js, REST APIs**
- 🚀 Working on **Full Stack Web Application**
- 🎯 Goal: **Building Scalable and User-friendly web**
- 💬 Ask me about **HTML, CSS, Javascript, React, Java, Python, MySQL**

I love exploring new technologies, building creative projects, and continuously improving my skills.

</td>

<td width="35%" align="center" valign="middle">

<img src="./new/shan_image.png" width="100%" alt="Shan Coding Illustration">

</td>
</tr>
</table>

---

<!-- ==================== TECH STACK ==================== -->

<h2 align="center">🛠️ Tech Stack & Tools</h2>

<div align="center">

### Programming Languages

<img src="https://skillicons.dev/icons?i=python,java,c,cpp,js,html,css&theme=light" />

### Frameworks & Libraries

<img src="https://skillicons.dev/icons?i=react,nodejs,bootstrap,flask,django&theme=light" />

### Databases & Tools

<img src="https://skillicons.dev/icons?i=mysql,mongodb,git,github,vscode,figma&theme=light" />

### Currently Exploring

<img src="https://skillicons.dev/icons?i=aws,docker,tensorflow,pytorch&theme=light" />

</div>

---

<!-- ==================== GITHUB STATISTICS ==================== -->

<h2 align="center">📊 GitHub Statistics</h2>

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=Shanthosh14-shan&show_icons=true&hide_border=true&bg_color=0D1117&title_color=EF93C4&icon_color=FF69B4&text_color=F8BBD0&ring_color=EF93C4&include_all_commits=true" />

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=[YOUR_USERNAME]&layout=compact&hide_border=true&bg_color=0D1117&title_color=EF93C4&text_color=F8BBD0" />

<br><br>

### 🔥 Contribution Streak

<img width="75%" src="https://streak-stats.demolab.com?user=[YOUR_USERNAME]&theme=dark&hide_border=true&background=0D1117&ring=EF93C4&fire=FF69B4&currStreakLabel=F8BBD0&sideLabels=EF93C4&dates=F8BBD0" />

</div>

---

<!-- ==================== ACTIVITY GRAPH ==================== -->

<h2 align="center">📈 Contribution Activity</h2>

<div align="center">

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=[YOUR_USERNAME]&bg_color=0D1117&color=F8BBD0&line=EF93C4&point=FF69B4&area=true&hide_border=true&custom_title=My%20GitHub%20Contribution%20Graph" />

</div>

---

<!-- ==================== CONTRIBUTION SNAKE ==================== -->

<h2 align="center">🐍 My Contribution Snake</h2>

<div align="center">

<img src="https://raw.githubusercontent.com/[YOUR_USERNAME]/[YOUR_USERNAME]/output/github-contribution-grid-snake-dark.svg" alt="GitHub Contribution Snake" width="100%" />

</div>

<!--
GITHUB ACTION SETUP:

1. Create a repository named exactly [YOUR_USERNAME].
2. Create .github/workflows/snake.yml
3. Add the following workflow.
4. Enable GitHub Actions and run the workflow.
5. The generated SVG will be stored in the output branch.

FILE: .github/workflows/snake.yml

name: Generate Contribution Snake

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - name: Generate Snake
        uses: Platane/snk@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark

      - name: Push Snake to Output Branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

-->

---

<!-- ==================== CONNECT WITH ME ==================== -->

<h2 align="center">💌 Let's Connect!</h2>

<div align="center">

<a href="https://www.linkedin.com/in/shanthoshkumar14/">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-EF93C4?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

<!-- <a href="https://x.com/[YOUR_X_USERNAME]">
  <img src="https://img.shields.io/badge/X-Follow-F8BBD0?style=for-the-badge&logo=x&logoColor=black" />
</a> -->

<a href="https://www.instagram.com/itz._shan__/">
  <img src="https://img.shields.io/badge/Instagram-Follow-FF69B4?style=for-the-badge&logo=instagram&logoColor=white" />
</a>

<!-- <a href="https://www.tiktok.com/@[YOUR_TIKTOK_USERNAME]">
  <img src="https://img.shields.io/badge/TikTok-Follow-EF93C4?style=for-the-badge&logo=tiktok&logoColor=white" />
</a> -->

<!-- <a href="https://www.youtube.com/@[YOUR_YOUTUBE_USERNAME]">
  <img src="https://img.shields.io/badge/YouTube-Subscribe-FF69B4?style=for-the-badge&logo=youtube&logoColor=white" />
</a> -->

<a href="mailto:rshanthoshkumar8@gmail.com">
  <img src="https://img.shields.io/badge/Email-Contact-F8BBD0?style=for-the-badge&logo=gmail&logoColor=black" />
</a>

<br><br>

### 💗 I'm always open to collaborations and new opportunities!

</div>

---

<!-- ==================== SUPPORT ==================== -->

<h2 align="center">🌷 Support My Work</h2>

<div align="center">

If you like my projects, consider giving them a ⭐!

Your support motivates me to keep learning, building, and sharing.

[![GitHub](https://img.shields.io/badge/Explore_My_Repositories-EF93C4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/[YOUR_USERNAME]?tab=repositories)

</div>

---

<!-- ==================== FOOTER ==================== -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=120&section=footer&text=Thanks%20for%20Visiting!&fontSize=25&fontColor=FFFFFF&fontAlignY=65" width="100%" />

### 💖 Keep Coding • Keep Growing • Keep Creating

<sub>Made with 💗 by SHANTHOSH KUMAR R | © 2026</sub>

</div>
