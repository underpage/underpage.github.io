# GitHub Pages
: 깃허브에서 지원하는 정적 사이트 호스팅 서비스  

**정적 사이트 생성기**
- jekyll
- hugo
- hexo 
- next
- nuxt
- gatsbyjs



## jekyll
: 루비 기반 텍스트 변환 엔진  
: 마크업 언어나 마크다운으로 작성한 문서를 설정한 규칙에 맞춰 정적 사이트 생성

```bash
gem install jekyll bundler

# 블로그 생성
jekyll new example 

# 실행
cd example && bundle install
bundle exec jekyll serve

## 변경된 파일만 빌드
bundle exec jekyll serve --incremental

## 빌드 상세 정보 확인
bundle exec jekyll serve --verbose

## Gemfile.lock에 x86_64-linux 플랫폼 추가
bundle lock --add-platform x86_64-linux


# 정적 사이트 생성
jekyll build

## 변화를 감지해 재생성
jekyll build --watch

## 빌드 과정 분석
jekyll build --profile


# 캐시 삭제
jekyll clear


# 웹 서버 실행
jekyll serve
>> localhost:4000
```



## 프로젝트 구성

```
github.io/
|-- .github/workflows/
|   `-- jekyll.yml                               # 빌드 및 배포
|-- _doc/                                        # 위키 문서
|-- _news/                                       # 뉴스 리포트(빌드할 때 ai-news-pipeline 저장소에서 가져옴)
|-- _includes/                                   # 여러 페이지가 같이 쓰는 HTML 조각
|-- _layouts/                                    # 페이지 레이아웃
|   |-- layout-page.html                         # 일반 페이지
|   |-- layout-markdown.html                     # 위키 문서
|   `-- layout-news.html                         # 날짜별 뉴스 기사
|-- _plugins/                                    # Ruby 확장 기능
|   |-- config.rb                                # 로컬과 배포 환경에 맞게 사이트 주소를 정함
|   |-- get_post_data.rb                         # 위키 문서 폴더를 읽어 메뉴, 목록, 태그 페이지에 쓸 문서 정보를 모음
|   |-- validate_frontmatter.rb                  # 문서에 적은 문서 간 연결 정보의 형식을 검사 (잘못되면 빌드 중단)
|   |-- set_modified_time.rb                     # 문서의 수정 날짜를 자동으로 갱신 (로컬 빌드만)
|   |-- set_search_json.rb                       # 검색, 대시보드, 지식 그래프가 읽는 문서 목록 파일을 만듦 (로컬 빌드만)
|   |-- summary_generator.rb                     # 요약하도록 표시한 문서를 AI로 요약해 문서에 넣음 (로컬 빌드만)
|   |-- sync_news.rb                             # 내 PC의 뉴스 저장소에서 리포트를 _news로 복사 (로컬 빌드만)
|   |-- get_news_data.rb                         # 뉴스 리포트로 뉴스 목록과 날짜별 기사 페이지를 만듦
|   |-- backup.rb                                # 빌드 전에 이전 빌드 결과(_site)를 백업 (로컬 빌드만)
|   `-- @utils.rb                                # 다른 플러그인이 같이 쓰는 함수
|-- assets/
|   |-- css/
|   |   |-- base.css                             # 모든 페이지의 기본 스타일
|   |   |-- common.css                           # 블로그 페이지 스타일
|   |   `-- tools.css                            # 대시보드, 지식 그래프 페이지가 같이 쓰는 스타일
|   |-- data/doc_items.json                      # 위키 문서 목록 (검색, 대시보드, 지식 그래프가 읽음)
|   |-- js/
|   |   |-- init.js                              # 페이지마다 필요한 스크립트를 불러옴
|   |   |-- common/                              # 공용 함수
|   |   `-- component/                           # 페이지 기능별 스크립트
|   `-- img/
|-- pages/                                       # 고정 페이지
|   |-- index.html                               # 전체 문서 목록
|   |-- about.html                               # 소개
|   |-- category.html                            # 카테고리별 문서 목록
|   |-- search.html                              # 문서 검색
|   |-- news.html                                # 뉴스 목록 (연도, 월 선택)
|   |-- dashboard.html                           # 대시보드 (위키 문서 현황, 월간 뉴스 통계)
|   `-- knowledge-graph.html                     # 위키 문서 사이의 연결을 그래프로 보여 줌
|-- tag.html                                     # 태그별 문서 목록
|-- 404.html                                     # 없는 주소로 들어왔을 때 보이는 페이지
|-- _config.yml                                  # Jekyll 설정 (빌드 규칙, 주소 형식)
|-- _url.rb                                      # 주소 목록 파일(_url.csv)에 빠진 문서 주소를 찾는 점검 스크립트
|-- Gemfile, Gemfile.lock                        # Ruby 의존성 목록
|-- sitemap.xml, feed.xml, robots.txt, llms.txt  # 검색 엔진, RSS 구독, AI 검색에 알려 주는 사이트 정보
`-- README.md
```