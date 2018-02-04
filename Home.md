# Django-stopout

패스트캠퍼스 웹개발 과정 [스탑아웃 과제](https://github.com/Fastcampus-WPS-7th/Tips/blob/master/stopout.md)에서
만든 모듈 위키

## 개발 환경
1. Mac OS X 10.13.3
1. python 3.6.4
1. PyCharm 2017.3.3 (Community Edition)  
Build #PC-173.4301.16, built on January 11, 2018  
JRE: 1.8.0_152-release-1024-b11 x86_64  
JVM: OpenJDK 64-Bit Server VM by JetBrains s.r.o

***

1. 웹툰 크롤러([crawler.py](crawler.py))

     네이버 웹툰에서 웹툰 정보를 크롤링 한다.

    1. 함수
        1. `get_url`
            - 웹에서 응답 텍스트를 반환
        1. `get_file`
            - 웹에서 파일을 로컬에 저장
        2. `get_episode_list`
            - 웹툰의 에피소드 리스트를 반환
    1. 클래스
        1. `Webtoon`
            - 웹툰 정보 및 에피소드 정보 리스트를 갖는 클래스 
        2. `EpisoddeData`
            - 에피소드 정보 클래스

***

2. Django 사이트

    웹툰 리스트 및 웹툰 에피소드 리스트를 보여주는 사이트.  
    각 정보는 네이버 웹툰에서 크롤링하여 업데이트 한다.

    1. 외부 모듈
        - 1번 과제에서 만든 [네이버 웹툰 크롤러](crawler.py)
    1. 모델
        - `Webtoon`
            - 웹툰 정보 처리
            - 웹툰 정보 및 에피소드 리스트 갱신
                - `get_webtoon_info`: 웹툰 기본 정보 갱신 - [웹툰 크롤러](crawler.py) 사용
                - `get_episode_list`: 에피소드 리스트 갱신( 지정된 페이지 ) - [웹툰 크롤러](crawler.py)사용
        - `Episode`
            - 에피소드 정보 처리
            - 에피소드 등록일을 Datetime으로 처리
    1. [django amdin action](https://docs.djangoproject.com/en/2.0/ref/contrib/admin/actions/) 사용
        - admin 사이트에서 커스텀 액션으로 웹툰 정보 갱신 가능하도록 추가
        ```python
        # admin.py
        
        class WebtoonPageForm(ActionForm):
            page = forms.IntegerField(required=False)
        
        
        class WebtoonAdmin(admin.ModelAdmin):
            actions = ['update_webtoon_info', 'update_webtoon_episode']
            action_form = WebtoonPageForm
            def update_webtoon_info(self, request, queryset):
                # get_webtoon_info 호출
            update_webtoon_info.short_description = '기본정보 갱신'
            
            def update_webtoon_episode(self, request, queryset):
                # get_episode_list 호출
            update_webtoon_episode.short_description = '에피소드 리스트 갱신'
        
        admin.site.register(Webtoon, WebtoonAdmin)
        ```
    3. Paginator 사용
        - 에피소드 리스트 페이지에서 페이징 처리
        
    4. Front-End Library
        - bootstrap 4.0
        - jquery 3.2.1
        - Font-Awesome 5.0.6
