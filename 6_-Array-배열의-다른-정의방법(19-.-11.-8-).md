## 배열

>> 인용문

* 배열은 []대괄호를 사용한다
* 배열은 문자열로 이루어진 그룹이다


```



public class HelloWorld {
	public static void main(String[] args) {
		
		//String[] classGroup = { "최진혁" , "최유진"  , "한이람", "이고잉"};
		
		String[] classGroup = new String[4]; //배열을 정리할때 new를 사용한다
		
		classGroup[0]="최진혁";//이름은 엘리먼트
		System.out.println(classGroup.length); //현재 변수에 담겨있는 값은 몇개인지가 아닌 이 변수는 몇개의 값을 수용할수있는가를 보여줌 즉 4
		classGroup[1]="최유진";//1은 인덱
		System.out.println(classGroup.length);
		classGroup[2]="한이람";
		System.out.println(classGroup.length);
		classGroup[3]="이고잉";
		System.out.println(classGroup.length);
		// 배열이란 특정한 정보를가진 데이터들을 서로 그루핑하는것을 말한다
	}
}

실행결과 :
4
4
4
4

```