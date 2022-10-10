## 코드 분할 및 프리페치
Next.js는 코드 분할을 자동으로 수행하므로 각 페이지는 **해당 페이지에 필요한 것만 로드**합니다.  
즉, 홈페이지가 렌더링될 때 다른 페이지의 코드는 처음에 제공되지 않습니다.
   
이렇게 하면 수백 페이지가 있는 경우에도 홈페이지가 빠르게 로드됩니다.  
요청한 페이지의 코드만 로드하면 페이지가 격리됩니다.   
특정 페이지에서 오류가 발생하더라도 나머지 애플리케이션은 계속 작동합니다.

또한 Next.js의 프로덕션 빌드에서 [Link](https://nextjs.org/docs/api-reference/next/link)구성 요소가 브라우저의 뷰포트에 나타날 때마다 **Next.js 는 백그라운드에서 연결된 페이지에 대한 코드를 자동으로 미리 가져 옵니다.** 

링크를 클릭할 때쯤이면 대상 페이지의 코드가 이미 백그라운드에서 로드되고 페이지 전환이 거의 즉각적으로 이루어집니다!

## [사전 렌더링](https://nextjs.org/learn/basics/data-fetching/pre-rendering)
- [사전 렌더링은](https://nextjs.org/docs/basic-features/pages#pre-rendering)
기본적으로 Next.js는 모든 페이지를 미리 렌더링합니다.  
즉, Next.js 는 클라이언트 측 JavaScript로 모든 작업을 수행하는 대신 **각 페이지에 대해 미리 HTML을 생성**합니다.  
생성된 각 HTML은 해당 페이지에 필요한 최소한의 JavaScript 코드와 연결됩니다.  
브라우저에서 페이지를 로드하면 해당 JavaScript 코드가 실행되어 페이지를 완전히 대화형으로 만듭니다. (hydrate)

- [자바스크립트를 비활성화하고](https://developer.chrome.com/docs/devtools/javascript/disable/), [Next로 만들어진 페이지](https://next-learn-starter.vercel.app/)를 열어보면 페이지가 잘 렌더링 되는 것을 확인할 수 있다. 이는 화면을 JS로 그리는 게 아닌, 미리 생성한 HTML을 가져다가 그렸다는 것을 알 수 있다.
- 같은 방법으로 NextJs가 아닌 [React로만 그려진 페이지](https://create-react-template.vercel.app/)를 JS를 비활성화 한 다음 접속해보면, 'You need to enable JavaScript to run this app.'라고 뜨는 것을 확인할 수 있다.

## 두 가지의 사전 렌더링
- SSR, SSG가 있다. 둘의 차이점은 페이지에 대한 HTML이 **'언제'** 생성되느냐이다.
- [SSG](https://nextjs.org/docs/basic-features/pages#static-generation-recommended)는 **빌드** 시 HTML을 생성하는 사전 렌더링 방법. 
사전 렌더링된 HTML은 각 요청에서 재사용 됨.
- [SSR](https://nextjs.org/docs/basic-features/pages#server-side-rendering)은 각 요청 에 대해 HTML을 생성하는 사전 렌더링 방법.
- Next에서는 **페이지 기준**으로 사전 렌더링을 채택할 수 있기 때문에 어떤 페이지는 SSG, 어떤 페이지는 SSR 방식을 쓰는 하이브리드 방식을 채택할 수 있다.

## SSG
`pages/blog/hello-world.tsx` 처럼 이미 만들어진 페이지를 정적으로 빌드하여 렌더할 수 있지만, 데이터를 외부에서 받아오는 경우(파일 시스템에 액세스하거나 외부 API를 가져오거나 빌드 시 데이터베이스를 쿼리)에도 SSG를 활용할 수 있다.  
Next.js는 [데이터를 사용한 정적 생성인, getStaticProps](https://nextjs.org/docs/basic-features/pages#static-generation-with-data)를 기본적으로 지원합니다.
- NextJs는 페이지를 내보낼 때 getStaticProps라고 하는 비동기 함수 역시 내보낼 수 있다.
  - [getStaticProps](https://nextjs.org/docs/basic-features/data-fetching#getstaticprops-static-generation)가 프로덕션에서 빌드 시간에 실행되고
  - 함수 내에서 외부 데이터를 가져와 페이지에 소품으로 보낼 수 있습니다.