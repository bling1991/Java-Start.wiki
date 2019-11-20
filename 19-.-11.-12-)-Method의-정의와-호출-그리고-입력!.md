## 메소드의 정의와 호출

> 여기는 부제목입니다

* 메소드의 장점은 재활용이 가능하며 코드량이 적고
* 유지보수가 뛰어나다 즉 예를들어 메소드를 사용하면 간단한 수정작업시 한번만 바꾸면 호출부분은 바꾸지 않아도 됨


```

public class HelloWorld {

	public static void numbering(int init, int limit) { //여기서 int limit이 바로 **매개변수**이며 영어로(파라미터)
		
		int i = init; //매개변수를 사용하여 입력받는다
		while (i<limit) {
			System.out.println(i);    //메소드 정의 부분 메소드를 정의할때는 ()괄호다음 {}중괄호가 있어야 정의
			i++;
		}
		
		
		
	}
	 
	
	
	
	public static void main(String[] args) {

		numbering(3, 10);      // 메소드 호출부분 메소드를 호출할때는 ()괄호 다음 아무것도 없다. 10은 **인자** 영어로 (아규먼트)
		
	}
}

```