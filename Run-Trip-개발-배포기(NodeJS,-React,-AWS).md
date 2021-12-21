***   
    
# prologue

2021년도 하반기엔 Back-end 개발자로서 부끄러운 구멍을 메우는데 집중했다.   
그리고 그간 메운 내용을 적용하여 개인 프로젝트를 개발하기로 하고 11월부터 개발 작업에 몰두했다.
   
   
***

# Development

## Backend & infra(AWS)

javascript, Node.js를 공부한지 오래되진 않았지만   
Backend 개발자로 3년 간 현업에서 일했던 짬이 있어서, 코딩 자체에 큰 어려움이 없었다.   
C#, python 에선 자주 다루지 않는 callback 과 비동기가 낯설긴 했지만 할만했다.   
   
문제는 infra 구성이었다.   
10년간 각종 복잡한 business logic 을 개발하면서 난이도 높은 개발 건도 척척 해냈지만  
도무지 남이 만들어 놓은 프로그램은 잘 사용하지 못한다.(메뉴얼 필수)  
   
AWS 에서 제품을 구성하는데 관건은 늘 권한 관련 문제였다.   
EC2, RDS, ElastiCache(REDIS) 각각 제대로 구성해서 샘플 코드를 성공적으로 실행하는데 몇 시간씩 걸렸다.   
ElastiCache 같은 경우는 동일 AZ 안에서만 접근 가능하기 때문에 local 에 별도로 REDIS를 설치하여 개발시 사용했다.   
        
       
## Frontend(UI)

처음에는 이번에 HTML/CSS/javascript 를 공부했으니 그 세 가지로 UI를 개발하려 했으나   
개발 구상 단계에서 굉장히 무례한 도전을 하려했다는 사실을 깨달았다.   
login 후 다른 페이지들을 접근할 때의 동작이 매끄럽기 위해선   
로그인 정보를 front 에서 가지고 있고, 그걸 기반으로 동작해야 하는데,   
내 손으로 하나하나 하기엔 쉽지 않음을 직감했다.   
   
난 Backend 개발자고 Web개발자로서 Front 영역을 전혀 모른다는 것이   
부끄러운 일이라는 생각에 Frontend 공부를 했으니 포기할 부분은 포기하고,   
기본적인 frame 이 구성되어있는 React 소스 코드를 바꿔서 사용하기로 한다.   

개발을 할 때 깊게 공부해서 하는 스타일이라 Frontend부분 수정 및 개발하는 부분이   
쉽지 않았지만 그만큼 느낀 것도 보람도 컸다.


***

# distribution

## 1. backend 배포
git 에 올린 최종 버전 소스코드를 EC2 에서 내려받아 실행을 시켰는데...   
   
![redis_error](https://user-images.githubusercontent.com/20063487/146309165-d1f3e5aa-3647-48aa-9fbc-ba54c65cf7cd.png)   
분명 ElastiCache-Redis 와 연결했으나 127.0.0.1 에 연결할 수 없다는 오류가 발생했다.   

여기서 내가 확인해본 사항은 아래와 같다.
- EC2와 ElastiCache-Redis 가 연결 가능한 상태인가? -> redis-cli 를 통해 확인
- connection 시 개발용 ip 로 연결을 시도했는가? -> console.log 를 통해 확인   
   
열심히 구글링하다가 npm redis 에서 connect 관련 코드를 확인해봤다. 

<pre><code>createClient({
    url: 'redis://alice:foobared@awesome.redis.server:6380'
});
</code></pre>
    
내가 작성했던 코드는 아래와 같았다. 

<pre><code>createClient('xxx.xxx.xxx.xxx');</code></pre>
    
구글링 했을 때 대부분 저런 식으로 코드를 사용한 것을 보면 REDIS 가 버전업 하면서 관련 코드가 바뀐 게 아닌가 싶다.   
위의 부분을 수정한 후 정상적으로 API 소스를 구동시킬 수 있었다.   
   
## 2. Frontend 배포
일단 S3 에 build 한 파일들을 올리고 CloudFront 에 배포하는 부분까지는 문제 없이 진행했다.   
문제는 올린 파일들이 정상적으로 동작하지 않으면서 시작됐다. 

### 1) Proxy
React 개발 시 편의성을 위해 ProxyMiddleware 를 사용했고, 이것이 build 후에도 잘 동작할 거라고 생각했다.   
그러나 build 후 메인 페이지에서 API 호출하는 부분에 아래와 같은 문구가 노출됐다.   
   
    You need to enable JavaScript to run this app.
   
구글링을 하면서 시도했던 것들은 아래와 같다. 
- 크롬 브라우저의 설정에서 javascript 를 사용하도록 한다.
- package.json 에서 proxy 와 homepage 를 설정한다.   
   
그러다 마지막으로 본 글은 꽤 충격적이었다. 

    Proxies are for development purposes only, and they are handled by webpack-dev-server. 
    On production you need to make the calls to the actual host.
    (이하생략)   
   
front-end 를 대충 공부하고 개발한 대가라고 생각하고 해결 방안을 모색했다.
CloudFront 에 API 서버를 연결해서 문제를 한방에 해결할 수 있지 않을까? 라는 생각을 했고 그걸 기반으로 자료를 찾았다.
   
https://www.rehanvdm.com/blog/cloudfront-reverse-proxy-api-gateway-to-prevent-cors   
   
위 사이트의 글을 참고하여 CloudFront 에 API 서버를 연결하여 작업을 진행했다.   
origin 에 API 서버를 등록하고, behavior 에 /api 이하가 접근하면 API 서버로 라우팅하도록 설정했다.   
결과는 대 성공이었다.(그러나 api 호출만 되고 다른 문제가 있어서 이 방법으로 끝까지 이용하진 못했다. 3) 을 읽어보시길...)

### 2) react-router-dom

메인 페이지에서 다른 페이지로 이동한 순간 403 오류가 발생했다.   
사실 이 부분은 배포를 진행하면서 스스로 의아했던 부분이기도 했다.   
내가 구성한 부분은 S3에 올린 파일들을 CloudFront 가 엣지 로케이션에 캐싱한 후 요청이 오면 전달해주는 방식이다.   
   
그런데 https://my-page.cloudfront.net/login 으로 접속하려면 S3 루트에 login.html 파일이 있어야 하지만   
나는 해당 파일을 만든 것이 아니라 app.js 에 route 만 추가했기 때문이다.   
   
![router](https://user-images.githubusercontent.com/20063487/146313518-3e783060-a2c6-4eb7-bf2b-9bad8672daf9.png)   
   
구글링을 통하여 위처럼 403, 404 오류가 발생했을 때 index.html 을 로딩하도록 설정하면서 이 문제는 해결됐다.   
   
### 3) Header 유실   
   
login 페이지로 진입하여 login까지 성공했다.   
모든 문제가 해결된 줄 알고 기뻐했으나 문제는 login 이 유지되지 않았다.   
확인해보니 session 유지를 위한 cookie 가 유실되고 있었다.   

    X-Cache: Miss from cloudfront   
   
구글링을 하면서 여러가지 옵션과 정책을 적용했으나 정상적으로 동작하지 않았다.   
X-Cache 만의 문제일 수도 있겠다 싶어서 Authorization Header를 사용하도록 로직을 수정했으나   
Authorization Header 도 마찬가지로 유실됐다.   
   
결국 API 서버에 CORS 설정을 추가하고, Front-End 에서 API Gateway 로 api 호출을 하도록 수정했다.   
   
### 4) Axios.defaults 가 야기한 문제들 
   
사실 이 문제는 Authorization Header를 적용하는 부분에서 발생했다.   
Login 성공시 모든 Header 에 Authorization 을 추가하기 위해 아래와 같은 코드를 추가했다.   
   
<pre><code>Axios.defaults.headers.common['Authorization'] = "Bearer " + token;</code></pre>   
   
잠시 정상적으로 동작하는 것 같던 코드는 페이지를 reload 하거나 다른 url로 진입 시 reset 되어 버렸다.   
그래서 이 부분 역시 app.js 에 default 코드를 추가하면서 해결했다.   
   
<pre><code>
function App() {
  Axios.defaults.baseURL = process.env.REACT_APP_API_URL;  // API Gateway에 할당된 URL
  let token = window.localStorage.getItem('auth');         // local storage 에 저장된 토큰이 있으면
  if(token) Axios.defaults.headers.common['Authorization'] = "Bearer " + token;  // default Header 에 추가

  return (   ... 생략 ... ) 

</code></pre>   
   
드디어 사이트가 정상적으로 구동되기 시작했다.   
너무 기뻤고, 해방감도 엄청났으나 그것도 잠시... 기능 테스트중 이미지 업로드를 하는데 400 bad request error 가 발생했다.   
   
이미지 업로드시 파일을 서버에 거쳐서 upload 하는 것이 불필요했기 때문에 pre-signed URL 을 Back-end 에서 발급해주어 front 에서 직접 S3 로 업로드했다.   
마지막에 작업한 Authorization Header를 추가한 부분이 pre-signed URL로 put 호출하는 부분에도 포함되면서 갑자기 오류가 발생한 것이다.   
   
<pre><code>
const config = { header: { content-type: 'multipart/form-data' },
                            transformRequest: [function (data, headers) {
                                delete headers.common['Authorization'];
                                return data;
                            }] };
response = await Axios.put(url, image, config);
if(response.status === 200)
{
    console.log('upload s3')
    ....
} 
</code></pre>   
   
위의 코드로 수정한 후 1차 개발을 마칠 수 있었다.

***

# epilogue   
   
3년 넘게 Web개발쪽 현업을 하면서 늘 운영 배포에서 방화벽이나 CORS 등 여러가지 문제때문에 애를 먹었었다.   
회사 서비스의 100분의 1도 되지 않는 규모의 이 사이트 역시 애먹이는 건 마찬가지였다.   
그러나 어느 정도 마음의 준비를 하고 시작했기 때문에 힘들었지만 힘들지 않았다.   
CORS 설정이든 세션 정보 저장방식의 변경이든 API서버 URL변경이든   
결국 모든 걸 혼자 다 해야 해서 힘들었지만 혼자 다 처리할 수 있어서 힘들지 않았던 것이다.   
   
현재는 기본 기능만 구성했으나 좀 더 살을 붙여볼 예정이다.