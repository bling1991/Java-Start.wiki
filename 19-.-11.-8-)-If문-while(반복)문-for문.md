## If문과 While문


* if(true) if(false) if(i<10){ syso("num"+1); }

* while 

* for(int i =0 ; i<10 ; i++){
}

* 반복문을 벗어나기 위해서는 break;가 필요하다 물론 무한루프라던지 필요한경우에만 사용
  중요) break 가 아닌 continue; 를 만나게 된다면 바로 컨티뉴를 만나자마자 다시 반복문으로 올라가게됨

```

public class HelloWorld {
	public static void main(String[] args) {
		
		int i = 0;
		if(i <10) {
			System.out.printf("Number : "+i);
			
			i++;
		}
		
		while (i<10) {
			System.out.println("Number : "+i);
			
			i++;
		}
		
	}
}
```