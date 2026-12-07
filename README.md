<!--
╔══════════════════════════════════════════════════════════════╗
║                  GITHUB PROFILE README                      ║
║                    SELVAVINAYAGAM                            ║
╚══════════════════════════════════════════════════════════════╝

CUSTOMIZE:
1. Replace all placeholders with your information.
2. Replace YOUR_USERNAME with your GitHub username.
3. Replace social media URLs with your profile links.
4. Enable the GitHub Action for the contribution snake.
-->

<div align="center">

<!-- Responsive Light/Dark Banner -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="[DARK_BANNER_URL]">
  <source media="(prefers-color-scheme: light)" srcset="[LIGHT_BANNER_URL]">
  <img width="100%" alt="Profile Banner" src="[LIGHT_BANNER_URL]">
</picture>

<br/>

<!-- Main Heading -->
<h1>
  Hey there, I'm SELVAVINAYAGAM 👋
</h1>

<!-- Animated Typing -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=EF93C4&center=true&vCenter=true&repeat=true&width=650&height=60&lines=MCA+Student+%7C+Aspiring+Full+Stack+Developer;MERN+Stack+Developer+in+Progress;Building+Modern+Web+Applications;Always+Learning+%7C+Always+Growing" alt="Typing SVG"/>
</a>

<br/>

<!-- Profile Badges -->
<p>
  <img src="https://komarev.com/ghpvc/?username=SELVAVINAYAGAM&label=PROFILE%20VIEWS&color=EF93C4&style=for-the-badge" alt="Profile Views"/>
  <a href="https://github.com/SELVAVINAYAGAM?tab=followers">
    <img src="https://img.shields.io/github/followers/SELVAVINAYAGAM?label=FOLLOWERS&style=for-the-badge&color=EF93C4&labelColor=1A1B27" alt="Followers"/>
  </a>
  <a href="https://github.com/SELVAVINAYAGAM?tab=repositories">
    <img src="https://img.shields.io/github/stars/SELVAVINAYGAM?affiliations=OWNER%2CCOLLABORATOR&style=for-the-badge&color=EF93C4&labelColor=1A1B27" alt="Stars"/>
  </a>
</p>

<br/>

</div>

---

<!-- ABOUT ME -->

<h2 align="center">💗 About Me</h2>

<table align="center" border="0">
<tr>
<td width="65%" valign="middle">

### Hey! Nice to meet you! 👨‍💻

I'm **SELVAVINAYAGAM**, an MCA student and aspiring Full Stack Developer passionate about building modern, responsive, and user-friendly web applications.

- 🎓 Pursuing Master of Computer Applications (MCA).
- 💻 Passionate about Full Stack Web Development.
- 🚀 Currently learning and building with the MERN Stack.
- 🌱 Exploring React.js, Node.js, Express.js & MongoDB.
- 🛠️ Interested in real-world problem-solving projects.
- 🎯 Goal: Become a professional Full Stack Developer.
- ⚡ Fun fact: I love learning new technologies and turning ideas into reality!

**"Code. Learn. Build. Repeat."**

</td>

<td width="35%" align="center" valign="middle">

<img src="[YOUR_PROFILE_IMAGE_OR_GIF_URL]" width="100%" alt="Developer Illustration"/>

</td>
</tr>
</table>

---

<!-- TECH STACK -->

<h2 align="center">💻 Tech Stack & Tools</h2>

<div align="center">

### Frontend Development

<img src="https://skillicons.dev/icons?i=html,css,js,react,bootstrap&theme=dark" />

### Backend Development

<img src="https://skillicons.dev/icons?i=nodejs,express,mongodb&theme=dark" />

### Programming Languages

<img src="https://skillicons.dev/icons?i=javascript&theme=dark" />

### Tools & Platforms

<img src="https://skillicons.dev/icons?i=git,github,vscode,postman,npm,vercel&theme=dark" />

</div>

---

<!-- GITHUB STATISTICS -->

<h2 align="center">📊 GitHub Statistics</h2>

<div align="center">

<!-- GitHub Stats -->
<img width="49%" src="https://github-readme-stats.vercel.app/api?username=SELVAVINAYAGAM&show_icons=true&count_private=true&hide_border=true&title_color=EF93C4&icon_color=FF69B4&text_color=F8BBD0&bg_color=0D1117" alt="GitHub Stats"/>

<!-- Top Languages -->
<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SELVAVINAYAGAM&layout=compact&hide_border=true&title_color=EF93C4&text_color=F8BBD0&bg_color=0D1117" alt="Top Languages"/>

<br/><br/>

<!-- GitHub Streak -->
<img width="75%" src="https://streak-stats.demolab.com?user=SELVAVINAYAGAM&theme=dark&hide_border=true&background=0D1117&ring=EF93C4&fire=FF69B4&currStreakLabel=F8BBD0&sideLabels=EF93C4&currStreakNum=FF69B4&sideNums=F8BBD0&dates=F8BBD0" alt="GitHub Streak"/>

<br/><br/>

<!-- Activity Graph -->
<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=SELVAVINAYAGAM&bg_color=0D1117&color=F8BBD0&line=EF93C4&point=FF69B4&area=true&area_color=EF93C4&hide_border=true" alt="Contribution Activity Graph"/>

</div>

---

<!-- CONTRIBUTION SNAKE -->

<h2 align="center">🐍 Contribution Snake</h2>

<div align="center">

<img src="https://raw.githubusercontent.com/SELVAVINAYAGAM/SELVAVINAYAGAM/output/github-contribution-grid-snake-dark.svg" alt="GitHub Contribution Snake"/>

</div>

<!--
IMPORTANT:
Create .github/workflows/snake.yml in your profile repository.

Add the following GitHub Action to automatically generate
your contribution snake animation.
-->

<details>
<summary>⚙️ GitHub Action Configuration</summary>

Create this file:

`.github/workflows/snake.yml`

```yaml
name: Generate Contribution Snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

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

      - name: Deploy Snake
        uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
