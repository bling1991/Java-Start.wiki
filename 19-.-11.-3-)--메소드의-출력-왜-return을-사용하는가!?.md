## 메소드의 출력

> 출력은 return

* 메소드를 이해하기 위해서는 입력값과 출력값을 본후에 그 메서드의 정의를 보는것이 빠르다
* 어째서 굳이 return 을 사용해서 출력을 해야하느냐?
* 중요! 단지 출력을 화면에 띄워주는간단한 코딩으로써는 호출로도 충분하지만
* 만약 이메일로 보내거나 할때는 System.out.mail 이라던지 등등 바꿔서 보낼수있기때문에



```

public class HelloWorld {

	public static String numbering(int init, int limit) { // 매개변수 init, limit
		
		
		String output=""; //output변수를 스트링
		
			while(init<limit) { 
				output += init; //output에 데이터를 넣어주고
				init++;
			}
			return output; // 아웃풋에 데이터를 입력후 매개변수 밖으로 보내준다
	}
		
		
		
		
	
	 
	
	
	
	public static void main(String[] args) {

		String result =numbering(3, 5); 		
		System.out.println(result); // 굳이 이렇게 하는이유는 나중에 프린트뿐만아니라 메일이라던지 다른곳에도 활용가능하기때문
	//  System.out.mail(result)     //물론 맞지않는 코딩이지만 이렇게 값을 메일로도 보낼수있
	//  System.out.file(result)     // 파일로도 보낼수 있기때문 이렇게 출력한
	
	}
}

```