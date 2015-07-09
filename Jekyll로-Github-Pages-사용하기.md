# Jekyll로 Github Pages 사용하기
문서(참조링크)를 작성해주신 분께 감사하며 ...

### 1.Jekyll 설치
[난 10년된 워드프레스에서 Jekyll로 마이그레이션](http://ilmol.com/2015/01/워드프레스에서%20Jekyll로%20마이그레이션.html)

이거 보고 따라하면 끝 ~
> 여기에서는 footnotes(각주)가 안먹힌다. 흠...


### 2.테마 설치
https://github.com/poole/lanyon

여러 테마중에 제일 좋아보여서 lanyon 테마 선택!   
이 테마를 입맛대로 한땀한땀 깍아서 만들 예정!

- http://jekyllthemes.org

### 3.마크다운 엔진 변경
GFM 스럽게 쓰고 싶다면 이렇게 하자.

_config.yml
```
# Build settings
markdown: redcarpet
markdown_ext:  markdown,mkdown,mkdn,mkd,md

redcarpet:
  extensions: ["footnotes", "smart", "tables", "autolink", "strikethrough", "space_after_headers", "with_toc_data", "fenced_code_blocks"]
```

- http://jekyllrb-ko.github.io/docs/configuration/
- http://ajoz.github.io/2014/06/29/i-want-my-github-flavored-markdown/

### 4.댓글
- Disqus
- https://help.disqus.com/customer/portal/articles/472138-jekyll-installation-instructions


### 5.카테고리
plugin 을 사용하지 않기 때문에 카테고리 이름과 동일한 디렉토리를 생성하여 그 안에 문서가 존재 해야한다.
- plugin 은 나중에 좋은게 있으면 찾아서 적용해 볼 것 ...
```shell
➜  _posts git:(master) ✗ pwd
/Users/naver/Documents/_github_/badkeyman.github.io/_posts
➜  _posts git:(master) ✗ ls -al
total 0
drwxr-xr-x   3 naver  staff  102  7  9 13:56 .
drwxr-xr-x  16 naver  staff  544  7  9 13:35 ..
drwxr-xr-x   3 naver  staff  102  7  9 13:35 category3
➜  _posts git:(master) ✗
```

front-matter
```
---
layout: post
title: 첫번째
category: categoryName
tags: [mark2html, node, markdown]
comments: true
---
```

view 로 노출하기
variable 에 대한 정확한 문서를 찾을 수 없어서, 스택오버플로우 솔루션을 그대로 가져와서 사용함
``` html
    {% for category in site.categories %}
    <li><a name="{{ category | first }}">{{ category | first }}</a>
      <ul>
      {% for posts in category %}
        {% for post in posts %}
          {% if post.title != nil %}
            <li><a href="{{ post.url }}">{{ post.title }}</a></li>
          {% endif %}
        {% endfor %}
      {% endfor %}
      </ul>
    </li>
    {% endfor %}
```

### 6.태그
front-matter
```
---
layout: post
title: 첫번째
category: categoryName
tags: [mark2html, node, markdown]
comments: true
---
```

view 로 노출하기
```html
    {% for tag in site.tags %}
    <li><a name="{{ tag | first }}">{{ tag | first }}</a>
      <ul>
      {% for posts in tag %}
        {% for post in posts %}
          {% if post.title != nil %}
            <li><a href="{{ post.url }}">{{ post.title }}</a></li>
          {% endif %}
        {% endfor %}
      {% endfor %}
      </ul>
    </li>
    {% endfor %}
```
### 7.페이지네이션
### 8.기타
- google analytics 가능한가?
- 폰트
- 검색
- 파비콘 변경
- 라이선스 문구(알고 쓰자)
- 레이아웃 기획(뭐가 필요한지 몰라)
- 운영기획?
- readme.md 작성
- 플러그인 추가

---
### 1.post 작성하기
front-matter
```
---
layout: post
title: 두번째
comments: true
---
```

### 2.page 작성하기
front-matter
```
---
layout: page
title: About
---
```

### 3.초안 활용하기
- http://jekyllrb-ko.github.io/docs/drafts/

### 4. markdown syntax
- https://help.github.com/articles/github-flavored-markdown/
- https://help.github.com/articles/markdown-basics/
- http://blog.kalkin7.com/2014/02/05/wordpress-markdown-quick-reference-for-koreans/

각주(footnotes)
```
각주 [^1] 는 이렇게 만든다.

[^1]: 각주다.
각주는 문서의 가장 밑에 원래 읽던 곳으로 돌아갈 수 있는 링크와 함께 추가된다.
```

줄넘기기(개행)
```
각 라인의 끝에  
2개 이상의 스페이스를 넣으면  
줄 넘기기(개행)가 된다.
HTML에서와 같이 마크다운(Markdown)에서도, 에디터상에서 엔터를 쳐서 줄을 넝겨도 브라우저상에서 표현될 때는 줄이 넘겨지지 않은 상태로 나온다.
```
---
### 이슈
건너지 말아야할 강을 건널수가 있으니, 소스 경로에 한글을 입력하지마라 !  
~~/Users/naver/Documents/내 문서/_github_/badkeyman.github.io~~
```
/Users/naver/Documents/_github_/badkeyman.github.io
```

---
### References
1. [난 10년된 워드프레스에서 Jekyll로 마이그레이션](http://ilmol.com/2015/01/워드프레스에서%20Jekyll로%20마이그레이션.html)
2. [Jekyll,Git 을 몰라도 무료 Github Pages 즐기기](http://ilmol.com/2015/01/Jekyll,Git%20을%20몰라도%20무료%20Github%20Pages%20즐기기.html)
3. [정적 웹사이트 생성기의 역습](http://blog.nacyot.com/articles/2014-01-15-static-site-generator/)
4. [정적 블로그 구축하기](http://static-blog-sample.libsora.so/posts/static-blog-sample/)
5. [jekyllrb-ko](http://jekyllrb-ko.github.io/docs/usage/)
6. [지킬 블로그에 페이지네이션과 태그 등 추가](https://nolboo.github.io/blog/2014/01/09/upgrade-jekyll-github-blog/)
7. [깃허브 페이지에 지킬 사이트 호스팅](http://jekyllis.com/tip/using-jekyll-with-github-pages/)
8. [Jekyll, 즐겁게 사용하기](http://jekyllis.com/environment/enjoy-jekylling/)
9. [Jekyll 기반 GitHub Pages 라이브러리 업그레이드](http://blog.saltfactory.net/jekyll/upgrad-github-pages-dependencies-in-jekyll.html)