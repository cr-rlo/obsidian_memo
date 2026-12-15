- common Js
	- Node Js 환경에서 주로 사용되는 모듈 시스템
	- require() 함수를 사용하여 모듈을 가져오고 module.exports를 사용하여 모듈을 내보냄
	- 이는 동기적으로 작동하며 모듈이 로드될 때까지 코드 실행이 중단됨
	- 서버 사이드 렌더링과 같은 환경에서 유리함
		- 서버 사이드는 모든 모듈이 로드된 후에야 코드가 실행되기 때문
	- 트리 셰이킹이 어렵다는 단점
		- 사용되지 않는 코드를 제거하기 어렵게 만듦
		- 동적 로드를 지원하기 때문
	- 브라우저 환경에서 사용하기 어려움
		- 브라우저에서는 비동기 로드가 필수적이라 브라우저 환경에서는 ES Module을 사용하는 것이 더 적합함
	- const moduleA = require('./moduleA');

	 moduleA.sayHello();

	module.exports = {
	  sayHello: function() {
		 console.log('Hello from CommonJS');
		}
	};
-  Es Module
	- 최신 자바스크립트 표준으로 import와 export 키워드를 사용하여 모듈을 가져오고 내보냄
	- 이는 비동기적으로 작동하며 브라우저 환경에서도 사용될 수 있도록 설계됨
	- ESM은 정적 분석이 가능하기 때문에 트리 셰이키이 용이함
		- 사용되지 않는 코드를 제거하여 번들 크기를 줄이는 데 유리함
		- ESM은 모듈의 의존성을 정적으로 분석할 수 있기 때문
	- ESM은 브라우저 환경에서 비동기 로드를 지원함
		- 브라우저에서 모듈을 로드할 때 페이지 로딩 속도를 저하시키지 않기 때문에 중요
	- import { sayHello } from './moduleA';

	  sayHello();

	  export function sayHello() {
		console.log('Hello from ES Module');
	}
## CommonJs 에서 ESM으로 전환하기
- CommonJS vs ESM 핵심 차이
	- Node.js 가 모듈 방식을 정하는 순서
		- 파일 확장자(.cjs -> CommonJs, .mjs -< ESM)
		- 가장 가까운 package.json의 "type"필드( "module" -> ESM, 없거나 "commonJs" -> CommonJs)
	- 문법차이
		- CommonJS: `module.exports`, `exports`, `require()`
		- SM: `export default`, `export`, `import ... from ...`, 동적 `import()`
		- - **ESM에서 CommonJS 쓰기:** ESM 환경에서도 `import`나 `import()`로 CommonJS 모듈을 가져올 수 있음
- ESM 환경에서 ts-node와 path-alias 문제 해결하기
	- typescript 프로젝트를 개발 실행할 때 빌드 파일을 미리 만들지 않고 바로 실행하려고 ts-node를 쓰곤 하는데 프로젝트 환경을 ESM으로 바꾸면 두 가지 난관이 발생
		- 타입스크립트로 코드를 쓰고, tsconfig에 규칙을 적으며 개발중엔 ts-node로 빠르게 돌려보는데 이때 간편한 별칭(@와 같은 path-alias)을 쓰다가 ESM 방식으로 맞물릴 때 경로를 못 찾는 문제가 발생한다는 의미
		- 1. ESM 환경에서 ts-node 실행방식
			- ESM으로 전환된 환경에서는 ts-node를 일반적인 CommonJs 방식처럼 쓰지 않고 ESM로더 옵션( --loader ts-node/ esm)등을 통해 실행해야 함
		- 2. tsconfig.json의 path-alias가 꼬이는 문제
			- typescript에서는 보통 @/components/...처럼 긴 상대경로를 줄여쓰기 위해 tsconfig.json에 paths 별칭(path-alias)를 설정함
			- 타입스크립트 컴파일러는 이 별칭을 알지만 실행 시점의 node.js는 위 별칭이 실제 어느 파일 경로인지 알 수 없음
			- 따라서 ESM 환경에서 ts-node로 실행할 때 경로해석에 실패하는 문제가 발생
		- 해결책
			- loader훅으로 경로 해석하기
				- 커스텀 로더의 resolve 훅을 만들어서 불러오려는 모듈 경로가 우리가 정의한 path-alias에 해당할 때 실제 파일 경로로 변환해 node.js에 넘겨주도록 처리함
				- 이렇게 함녀 일일이 상대 경로로 뜯어 고치지 않고도 ESM 환경에서 정상 동작하게 만들 수 있음
- CommonJs 관련 코드 패키지를 ESM으로 컴파일 할 때의 문제
	- 프로젝트가 커지면 한 군데만 ESM으로 바꾸는게 아니라 공통 코드나 실행기 같은 여러 패키지 영역이 얽히게 됨
	- 어떤 코드는 CommonJs 문법이나 전제를 쓰고 있는데 상위 설정이나 빌드 옵션을 ESM으로 바꾸면서 문법 실행 환경 충돌이 날 수 있음
	- 또한 CommonJS와 ESM을 모두 지원하려다 보면 설정이 복잡해지고 어느 패키지에서 어떤 모듈 형식을 책임지고 빌드 실행하는지 경계가 흐려지면 디버깅이 훨씬 어려워짐
		- 공유 패키지 (share)
			- 불필요하게 양쪽을 억지로 다 맞추려 복잡한 설정을 얹기 보다 전환 방향에 맞춰 ESM 기준으로 깔끔하게 구성함
		- 실행 패키지(runner)
			- 실제 실행을 담당하는 쪽에서 발생하는 모듈 해석 컴파일 문제는 실행 환경쪽에서 명확히 책임지고 처리하도록 경계를 나눔
			- 즉 어디서 변환/해석 할 것인가 의 책임을 섞지않고 역할별로 분리해 충돌을 줄이기
## JSDoc
- 자바스크립트 또는 타입스크립트 코드안에 /** ... * / 모양의 특별한 주석으로 함수나 변수의 설명, 입력값 반환값의 타입을 적어두는 규칙
- 일반 주석은 사람이 읽으라고 메모만 남기는 것이지만 JSDoc은 정해진 태그( @params, @returns 등)을 써서 코드 편집기나 문서 생성 도구가 그 내용을 이해할 수 있게 만든 주석임
	- @param {number} a - 첫 번째 숫자 
	* @param {number} b - 두 번째 숫자
	* @returns {number} 두 숫자의 합
* 다른 파일에서 add라고 입력할 때 파라미터 값으로 뭘 넣어야힐지 결과로는 숫자가 오는지 팝업으로 알려줌
* 코드를 별도로 변환하지 않고 순수 자바스크립트 그대로 두면서도 편집기나 검사 도구를 통해 힌트나 경고를 받을 수 있음
* API 문서를 자동으로 만들 수 있음
	* 코드에 적어둔 JSDoc 설명을 바탕으로 HTML 문서 같은 깔끔한 레퍼런스 문서를 뽑아낼 수도 있음
* 관련 논쟁
	* JSDoc이 타입스크립트보다 나은가?
		* 타입스크립트는 브라우저나 노드.js가 직접 읽을 수 없어서 항상 자바스크립트로 바꾸는 변환(컴파일)과정과 설정 등이 필요함
		* 반면 JSDoc은 그냥 주석이기 때문에 변환 과정 없이 바로 실행됨
		* 파일이 원래 모습 그대로 들어가니까 디버깅도 쉽고 도구 설정도 훨씬 가벼움 
	* 타입스크립트가 있는데 JSDoc이 왜 필요한가
		* JSDoc으로 복잡한 객체 모양이나 고급 타입을 적으려면 주석이 엄청 길어지고 지저분해지나 타입스크립트는 언어 문법 자체에 타입이 녹아있어 읽고 쓰기 훨씬 간결하고 강력함
		* 또한 타입스크립트는 실수를 코드 문법 차원에서 막아주는데 굳이 장황한 주석 문법을 쓸 필요가 없다는 주장도 있음
	* 둘은 서로 보완 관계다
		* 타입스크립트는 a:number처럼 자료형(타입)만 알려줄 뿐 이 숫자가 세금 포함 가격인지 할인전 가격인지 같은 의미 설명은 해주지 않음
		* 그래서 실무에서는 타입은 타입스크립트로 잡고 그 위에 JSDoc 주석으로 이 함수의 목적 주의사항 사용예시 등을 적어서 에디터 팝업에서 설명과 타입을 한 번에 보게 만드는 방식을 많이 씀
* JSDoc 문법
	* / **  * @태그 {타입} 변수명 - 설명 * /
	* 태그를 사용해 주석 영역 구분
		* 태그는 블록 태그와 인라인 태그로 나뉨
	* @returns 태그로 반환 값을 설명하거나
	* @example태그로 함수 사용 예시를 추가할 수 있음
	* @link 태그로 다양한 정보를 효과적으로 연결할 수 있음
		* 코드 활용 예제를 넣거나 외부 리소스와 연결해 함수나 UI 요소의 시각 정보를 제공할 수 있음
		- {@link URL 변수명} 
## NaN === NaN이 왜 false인가
- NaN은 어떤 값과도 같지 않다
- 등호 연산자로 NaN인지 판별할 수 없고 isNaN을 써야함
- NaN은 계산 실패, 숫자가 아닌 상태를 뜻함
- Number.isNaN같은 전용함수를 사용해야 함
- `isNaN(값)` (전역 함수)
	-어온 값이 숫자가 아니면 먼저 숫자로 변환(`Number(값)`)을 시도한 뒤, 그 결과가 `NaN`인지 판별
- Number.isNaN(값)
	- 입을 바꾸지 않고 오직 값이 진짜 `NaN`일 때만 `true`
	- `'hello'`나 `undefined`처럼 `NaN`이 아닌 값에는 무조건 `false`
## SetTimeOut
- setTimeOut( )전역 함수는 지정한 시간이 지난 뒤 함수나 코드를 딱 한 번 실행하도록 예약하는 타이머 기능
- const timerId = setTimeout(함수, 지연시간_밀리초, 인자...);
	- 밀리초 이후에 함수(인자)를 한 번 실행
- 실무에서 꼭 알아야 할 주의점 4가지
	- 코드를 멈춰 세우는 함수가 아님
		- 비동기로 동작하므로 뒤에 이어지는 코드를 n초씩 기다리게 하지 않음
	- 지정한 시간보다 더 늦게 실행될 수도 있음
		- delay:1000을 적었더라도 최소 1초 뒤에 실행 대기열에 올라간다는 뜻이지, 정확한 1.000초를 보장하지는 않음
		- 메인스레드가 바쁜 작업을 하고 있거나 setTimeout이 여러 번 충접될 때(표준 상 5번 이상 중첩 시 0이어도 최소 4ms 간격 강제 등) 실제 시간은 더 길어질 수 있음
	- delay에 숫자가 아닌 값을 넣으면 암묵적으로 숫자로 바뀜
		- "1000" => 숫자 1000으로 변환되어 1초 뒤 실행
		- "1초" => 숫자로 바꿀 수 없어 0으로 취급되어 지연 없이 바로 실행, 예상치 못한 동작을 막으려면 항상 숫자를 넣기
	- 객체 메서드를 그대로 넘기면 this가 바뀔 수 있음
		- 객체 메서드를 setTimeout( obj.method, 1000 )처럼 단독으로 넘기면 실행될 때 원래 속했던 객체(obj)가 아니라 기본 전역문맥(window등)을 가리켜 this가 꼬일 수 있음
		- 화살표 함수나 익명 함수로 감싸기: `setTimeout(() => obj.method(), 1000)`
		-  `.bind(obj)`로 묶어주기: `setTimeout(obj.method.bind(obj), 1000)`
## setTimeout(fn, 0)이 가끔 유용한 이유
- setTimeout( fn, 0 )은 지금 당장 실행하지 말고 브라우저가 현재 하던 일(특히 화면 DOM 반영, 정리)을 마친 뒤 다음 차례에 실행해달라고 순서를 한 박자 미루는 기술
- 문제 상황
	- 드롭다운 상자를 화면에 새로 만들어 넣고, 그 중 특정 항목이 미리 선택된 채로 시작하게 구현하려 함
	- 그러나 1번을 선택하게 명령했음에도 다른 것이 선택되는 버그가 발생
		- 브라우저가 화면을 다 그리기도 전에 자바스크립트 코드가 1번을 선택하라고 명령했기 때문
		- 자바스크립트 코드가 한창 실행되는 동안에는 브라우저가 화면을 갱신 정리하는 작업이 잠시 미뤄질 수 있음
- 해결방법
	- alert( )를 띄우기
		- field.selectedIndex = element.index;
			alert("잠시 멈춤"); // 팝업이 뜨면서 실행 흐름이 멈춤
		- alert( )는 사용자가 확인을 누를 때 까지 자바스크립트 코드 실행이 그 자리에서 멈춤
		- 자바스크립트가 멈춰았는 동안 브라우저가 화면을 그리거나 갱신, 정리할 틈이 생기면서 꼬였던 드롭다운 상태가 제자리를 잡을 수 있었기 때문에 의도한대로 동작됨
	- setTimeout( fn,0 )을 쓰기
		- setTimeout(() => {
			  field.selectedIndex = element.index;
				}, 0);
		- setTimeout은 함수를 바로 실행하지 않고 현재 실행중인 코드의 흐름이 끝난 뒤 타이머 대기열(큐)를 거쳐 다음 턴에 실행되도록 예약함
		- 
## 코드의 출력 이유
- const arr = [10, 20, 30];
- arr.customProp = 'test'; 
- for (const key in arr) { console.log(key); }
	- 이 코드를 실행하면 "0", "1", "2", "customProp" 순서로 출력됨
	- for.. in이 배열의 값이 아니라 객체의 모든 열거 가능한 속성 이름(키)를 훑는 반복문이기 때문
	- arr.customProp = 'test'; 여기서 customProp는 배열 요소가 아니라 임의로 붙인 속성
	- for...in은 이 키(이름)들을 하나씩 꺼내 key에 담음
		- 따라서 배열의 값이 아니라 키가 나옴
		- 값이 필요하다면 arr[key]로 접근할 것
- 그렇다면 위 코드를 for...of로 바꾼다면?
	- for( const value of arr ){ console.log(value ); }
	- 이 경우에는 배열의 요소 값인 10,20,30만 출력되고 customProp는 나오지 않음
	- for ..of가 객체의 속성 이름이 아니라 배열에 담긴 순서 있는 값(반복 가능한 요소)만 꺼내도록 만들어졌기 때문
## typeof 연산자
- typeof 값은 그 값의 자료형을 "number", "string", "object"같은 문자열로 돌려주지만, null이 "object"로 나오는 등 꼭 알아둬야 할 역사적 문법적 예외가 있는 연산자
- number
	- 42, 3.14, NaN, infinity등
	- NaN도 타입은 number
- bigint
	- 42n
	- 아주 큰 정수용 BigInt 타입
- string
	- "안녕", " "
	- 글자 문자열
- boolean
	- true, false
	- 참 거짓
- undefined
	- undefined
	- 값이 정해지지 않은 상태
- symbol
	- Symbol( )
	- 고유한 식별자 심볼
- function
	- function( ){ }
	- class C { }
	- 함수와 클래스도 function 으로 나옴
- object
	- { a: 1 }, [ 1, 2 ], new Date( ), /abc/
	- 배열, 날짜, 정규식 모두 object로 뭉뚱그려 나옴
	- null도 마찬가지
- typeof는 +같은 덧셈 연산자보다 우선순위가 높아서 괄호 필요할 때도 있음
## forEach
- const arr = [10, 20, 30]; 
- arr.forEach((value, index) => { console.log(\`index: ${index}, value: ${value}\`); 
- if (index === 0) { arr.push(40); arr.push(50); } });
- 



- forEach( 콜백함수, thisArg )는 배열( 또는 배열처럼 생긴 객체 )의 0번부터 길이 -1번까지 오름차순으로 돌며, 실제로 존재하는 칸마다 콜백(값, 인덱스, 대상객체)를 실행하고 undefined 를 돌려주는 메서드 입니다.
- 핵심 규칙들
	- 실제로 존재하는 칸만 돎
		- 배열에 비어있는 칸 ( 예: const a = [1, , 3]의 1번 칸 )이 있으면 그 칸은 건너뜀
	- thisArg를 주면 this로 씀
		- arr.forEach(fn, myobj)처럼 두 번재 인자 thisArg를 넘기면 콜백 안의 this가 myObj가 됨
		- 안주면 기본값으로 undefined가 됨
	- 콜백에 인자 3개를 넘겨줌
		- 요소값, 인덱스 번호, 순회중인 원본 객체.배열 순서대로 전달됨
	- 도중에 배열이 바뀌면?
		- forEach가 시작될 때 처리 범위가 먼저 정해짐
		- 도중에 뒤에 새 요소를 push해도 처음 정해진 범위를 넘어가면 방문하지 않음
		- 가존 요소 값이 바뀌면 그 칸에 방문할 시점의 바뀐 값이 넘어감
		- 아직 방문 전인 요소가 삭제되면 방문하지 않음
		- forEach 자체가 원본을 억지로 바꾸지는 않지만, 콜백 안에서 원본을 직접 수정하면 바귈 수 있음
- 내부 실행 순서
	- 1. 대상(this)를 객체로 바꿈
	- 2. 배열 같은 길이(length)를 구함
	- 3. callbach이 호출 가능한 함수가 아니면 TypeError 에러를 냄
	- 4. 시작 번호 k = 0 으로 둠
	- 5. k < length 인 동안 반복
		- k를 문자열키로 바꿈
		- 그 키가 실제로 있는지 확인
		- 있으면 값을 꺼내 callback( 값, k, 대상 )을 실행
		- k를 1늘림
	- 6. 끝나면 undefined를 반환
		- forEach는 새 배열을 만들어 돌려주지 않고 항상 undefined 를 돌려줌
- 배열 전용이 아니라 범용적임
	- 꼭 진짜 Array가 아니어도 length 속성과 0,1,2.. 번호 속성만 갖춘 객체나 Array.prototype.forEach.call(...) 에도 빌려써서 돌릴 수 있음
- 마지막 정리
	- 배열 안에 들어 있는 물건들을 처음부터 끝까지 하나씩 꺼내서, 함수를 시키는 도구
	- const fruits = ["사과", "바나나", "포도"];

	 fruits.forEach(function (fruit) {
		  console.log(fruit + " 맛있어!");
		});
## Do not use forEach with async-await
- 비동기( async/await )코드에서 forEach를 쓰면 위험한 이유
	- forEach는 기다려주는 기능이 없으므로 async/await과 함께 쓰면 일이 끝나기도 전에 다음 줄로 넘어가버림
	- 순서대로 하려면 for..of를, 한꺼번에 처리하려면 Promise.all( 배열.map(...) )을 쓰기
- for (const player of players) {
	  await givePrizeToPlayer(player);
		}
  await sendEmailToAdmin('모든 상 지급 완료');
	- 이렇게 하면 상 주기가 완전히 끝난 뒤 sendEmailToAdmin 실행
- await Promise.all(
	  players.map((player) => givePrizeToPlayer(player))
	);
  await sendEmailToAdmin('모든 상 지급 완료');
	- map( )으로 상주는 작업 묶음(promise)를 만든 뒤, Promise.all( ... )로 이 작업들이 전부 끝날 때까지 기다리라고 시킴
	- 여럿이 동시에 진행되므로 빠르고 전부 끝난 뒤에 sendEmailToAdin이 실행됨
- 다른 배열 메서드(filter, some)등에서 주의할 점
	- 배열 메서드 대부분은 비동기 작업을 기다려 주도록 만들어지지 않음
	- 예를들어 filter( )안에 async 함수를 넣으면 
	- // 나쁜 예
		const goodPlayers = await players.filter(async (player) => {
		  const score = await calculateLatestScore(player);
		  return score >= 100;
			});
		- async 함수는 결과 대신 나중에 결과를 주겠다는 약속Promise를 돌려줌
		- filter( )는 점수를 기다리지 않고 약속 객체가 온 것을 확인 후 참 값으로 착각해서 모두 통과시켜 버림
		- 따라서 비동기 조건으로 걸러내려면 먼저 점수를 구하거나 Promise.all을 활용하는 등 비동기에 맞게 따로 처리해야 함
## 헷갈리는 부분
- 콜백은 비동기인가?
	- 콜백은 맡긴 함수
	- 나중에 불러달라고 넘기는 함수일뿐 무조건 비동기(기다렸다가 나중에 일어나는 일)이라는 뜻은 아님
	- forEach의 콜백은 지금 바로 실행됨
		- ["사과", "바나나"].forEach((과일) => { ... })를 하면 기다림 없이 지금 이 자리에서 바로 사과 한 번, 바나나 한 번 바로바로 실행하고 끝남
		- forEach가 돌려주는(return) 것은 콜백이 아니라 undefined 
		- forEach는 우리가 건네준 콜백 함수를 호출해 줄 뿐
- Promise란?
	- 나중에 결과 줄게 하는 약속
	- 인터넷에서 데이터를 가져오거나(서버 요청), 파일을 읽거나, 몇 초 기다리는 일처럼 시간이 걸리는 일
	- 자바스크립트는 이런 일이 끝날 때까지 멍하니 서 있지 않고, 대신 Promise라는 결과표/ 약속 상지를 먼저 뚝딱 만들어 손에 쥐여 줌
	- 지금 당장: 아직 결과가 안 나왔지만 나중에 성공하면 값을, 실패하면 에러를 주겠다는 약속 상자를 return 
	- 나중: 일이 끝나면 그 상자 안에 실제 결과가 채워짐
- async/await
	- 시간이 걸리는 일(promise)을 할 때, 이거 다 끝날 때까지 잠깐 기다렸다가 다음 줄 싱행해 라고 편하게 쓰게 해 주는 문법
	- async: 함수 앞에 async를 붙이면 그 함수는 <mark style="background: #FFB8EBA6;">무조건 Promise</mark>를 돌려줌
		- async function sayHello() {
			  return "안녕!";
			}

			sayHello(); // "안녕!" 글자 그대로가 아니라, "안녕!"이 담긴 Promise(약속 상자)가 나옴
			
	- await: 이 일이 끝날 때까지 여기서 기다려(단, async가 붙은 함수 안에서만 쓸 수 있음)
	- async function awardAllPrizes() {
	  await givePrizeToPlayer("철수"); // 철수 상 줄 때까지 기다림
	  await sendEmailToAdmin("완료");  // 다 끝난 뒤에 메일 보냄
		}
- forEach와 async/await은 무슨 상관?
	- `forEach` 바깥줄은 forEach가 금방 끝났다고 생각 하고 상이 다 전달되기도 전에 sendEmailToAdmin을 먼저 실행해 버릴 수 있음
	- 또 forEach는 콜백 안에서 생긴 Promise 상자들을 모아 두거나 기다려 주지 않기 때문에 에러가 나도 알아차리기 어려움 