# 작가와 직접 교감하는 예술 소비 플랫폼 랜딩페이지

AIDA 구조에 맞춘 반응형 랜딩페이지로, Formspree를 통한 이메일 수집과 GitHub → Vercel 배포가 가능합니다.

## 🚀 배포 방법

### 1. Formspree 설정
1. [Formspree.io](https://formspree.io)에서 계정 생성
2. 새 폼 생성 후 Form ID 복사
3. `index.html` 파일에서 `YOUR_FORM_ID`를 실제 Form ID로 교체

### 2. GitHub에 업로드
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/your-repo-name.git
git push -u origin main
```

### 3. Vercel 배포
1. [Vercel.com](https://vercel.com)에서 GitHub 계정 연결
2. 저장소 선택 후 "Deploy" 클릭
3. 자동으로 배포 완료

## 📱 기능
- ✅ AIDA 구조 기반 콘텐츠 구성
- ✅ 완전 반응형 디자인 (모바일/데스크톱)
- ✅ Formspree 이메일 수집 폼
- ✅ 스크롤 애니메이션
- ✅ GitHub/Vercel 배포 최적화

## 🎨 섹션 구성
1. **Hero Section** - 주목도 끌기 (Attention)
2. **Problem Section** - 문제 공감 (Interest)  
3. **Solution Section** - 솔루션 제시 (Desire)
4. **Testimonials** - 고객 후기 (Desire 보강)
5. **CTA Section** - 행동 유도 (Action)

## 📝 수정 사항
- Formspree Form ID 교체 필요
- 필요시 색상/폰트/콘텐츠 수정 가능
- 모든 스타일이 HTML 파일 내에 통합되어 있음
