## GitHub 프로필 꾸미기 (anuraghazra 스타일)

### 1. 레포지토리 포크 후 해야 할 일

먼저 [anuraghazra/anuraghazra](https://github.com/anuraghazra/anuraghazra) 레포지토리를 포크했으면, **이제 내 GitHub 계정에서 이 레포지토리를 수정해서 나만의 프로필 레이아웃으로 만드는 과정**이 필요하다.

---

### 2. 포크한 레포 확인 및 이름 설정

포크하면 생긴 레포지토리는 `내아이디/anuraghazra` 형식이다. 그런데 GitHub는 **"내 GitHub 아이디와 똑같은 이름의 레포지토리"를 특별히 프로필 페이지로 인식**한다.

✅ 따라서 반드시 아래처럼 이름을 바꿔줘야 한다:

```bash

[현재]   ->  yomce/anuraghazra
[변경 후] ->  yomce/yomce

```

> ⚠️ 이 과정을 거쳐야 https://github.com/yomce 에 들어갔을 때 자동으로 프로필 README가 보인다.
> 

---

### 3. README.md 수정하기

이제 레포지토리 안의 `README.md` 파일을 열고 내용을 자유롭게 수정한다. anuraghazra는 예쁜 프로필 구성을 위한 템플릿을 이미 넣어놨으니까, **기본 구조를 참고해서 나만의 내용으로 바꾸면 된다.**

예시:

```
### 안녕하세요! 🙌 저는 욤쓰입니다.
- 🔭 현재 크래프톤 정글에서 몰입중입니다.
- 🌱 자료구조와 시스템 프로그래밍에 관심이 많아요 :)
- 🐱 고양이와 GitHub를 사랑합니다

---

###  GitHub 통계

[![Anurag's GitHub stats](https://github-readme-stats.vercel.app/api?username=yomce&show_icons=true&theme=tokyonight)](https://github.com/anuraghazra/github-readme-stats)

```

* `username=` 뒤에 있는 이름은 반드시 **내 GitHub ID로 바꿔야 내 통계가 나온다!**

---

### 4. GitHub Pages로 프로필 미리보기? (선택 사항)

`README.md`는 프로필 레포 안에만 존재하면 GitHub에서 자동으로 프로필처럼 보여주지만, **웹사이트처럼 예쁘게 꾸미고 싶다면 GitHub Pages를 사용할 수도 있다.** 다만 anuraghazra의 이 프로젝트는 기본적으로 GitHub Pages는 필요 없다.

> 참고용으로 알고만 있으면 좋음!
> 

---

### 5. 수정 후 커밋 & 푸시

웹에서 수정했다면 자동으로 저장되지만, 로컬에서 수정할 경우에는 반드시 아래처럼 커밋과 푸시를 해줘야 한다:

```bash

git add README.md
git commit -m "Customize my GitHub profile"
git push origin main

```

---

### 6. 변경 사항 확인

이제 `https://github.com/내아이디` 에 접속하면 **방금 수정한 내용이 프로필에 바로 반영된다.**

이게 끗! 너무 간단하다 😸

---

### 💡 추가 팁: anuraghazra 스타일 깃허브 위젯 사용하기

anuraghazra는 다양한 GitHub stats widget도 만든 사람이라서, 본인의 스타일을 잘 녹여넣으려면 아래 위젯들도 활용해보자.

- 깃허브 통계:
    
    `https://github-readme-stats.vercel.app/api?username=내아이디`
    
- 가장 많이 사용한 언어:
    
    `https://github-readme-stats.vercel.app/api/top-langs/?username=내아이디`
    
- 잔디 그래프 스타일 커스터마이징도 가능하다!
