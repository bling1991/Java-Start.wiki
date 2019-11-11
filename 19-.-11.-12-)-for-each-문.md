## for each 란?

>>

* for each 란 while과 for문의 관계처럼 for문에서 사용하던 반복되는 귀찮은 작업을 해결하기 위해 나왔다
* for문보다 실수도 적으며 복잡하게 i=0같은 초기화나 반복문에 사용하는 귀찮은 일이 줄어든다
* **즉 반복문과 배열은 뗄수없는 밀접한 관계!!**

```

public class HelloWorld {
	public static void main(String[] args) {
		
	
		String[] members = {"최진혁" , "최유빈", "한이람" };
	
		for(String e : members) {   //콜론 뒤에있는 변수의 데이터를 하나씩 반복문으로 가져와서 e라는 변수에 담아준다는 뜻
			System.out.println(e +"가 상담 받았습니다");
		}
		
		
	}
}




```


>> 실행결과 :
최진혁
최유빈
한이람