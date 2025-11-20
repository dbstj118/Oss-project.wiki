**기본**
```
package PackageName //파일이 위치할 패키지 선언

public class ClassName { //클래스 선언
  public static void main(String[] args) { //main() 메소드 선언
    //실행 코드
  }
}
```

**출력**
```
System.out.println("출력 후 줄바꿈");
System.out.print("출력 후 줄 변환 없음");
System.out.printf("형식문자열", 값1, 값2...);
```

**스캐너**
```
package ch02.sec13;

import java.util.Scanner;

public class ScannerExample {
  public class void main(String[] args) {
    Scanner s = new Scaaner(System.in);

    System.out.print("x 값 입력 : ");
    String strX = s.nextLine();
  }
}
```

**랜덤**
```
int num = (int)(Math.random() * 100); // 0~99 사이 랜덤 정수
```