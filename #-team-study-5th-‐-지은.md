# team study 5th
🗓️ 스터디 기간 : 1/6~1/12

----

## 스프링
### 1. 스프링 시큐리티
### 2. 스프링부트 파일 업로드
### 3. 스프링부트 페이징 구현 (예습)
- 기타 강의 > 스프링부트 페이징구현 참고
https://github.com/yonggyo1125/lectureETC

----

## 자바
### 1. 날짜와 시간
### 2. 조별 과제 
- 달력 만들기(하기 주소를 클릭하여 문항 확인)
- 제한 사항 
   - 1) 자바 time 패키지의 핵심 클래스를 사용할 것
   - 2) 조원 모두 각각 만들어 보고 취합하여 메일로 제출(yonggyo00@kakao.com)
   - 3) 제출 기한 : 2024-01-08(월) / 오후 10시 전

```java
import java.time.LocalDate;
import java.time.YearMonth;
import java.util.InputMismatchException;
import java.util.Scanner;

public class Calendar {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int year = 0;
        int month = 0;

        // 년도 입력
        while (true) {
            try {
                System.out.print("년도를 입력하세요: ");
                year = scanner.nextInt();
                break;
            } catch (InputMismatchException e) {
                System.out.println("올바른 숫자를 입력하세요.");
                scanner.nextLine();
            }
        }

        // 월 입력
        while (true) {
            try {
                System.out.print("월을 입력하세요: ");
                month = scanner.nextInt();
                if (month >= 1 && month <= 12) {
                    break;
                } else {
                    System.out.println("올바른 월을 입력하세요 (1에서 12 사이).");
                }
            } catch (InputMismatchException e) {
                System.out.println("올바른 숫자를 입력하세요.");
                scanner.nextLine();
            }
        }

        // 입력받은 년도와 월에 해당하는 YearMonth 객체 생성
        YearMonth yearMonth = YearMonth.of(year, month);

        // 해당 월의 첫 날 
        LocalDate firstDay = yearMonth.atDay(1);

        // 해당 월의 마지막 날
        LocalDate lastDay = yearMonth.atEndOfMonth();

        // 요일 출력
        System.out.println("일  월  화  수  목  금  토");

        // 첫 주의 공백 출력
        int dayOfWeek = firstDay.getDayOfWeek().getValue();

        for (int i = 0; i < dayOfWeek; i++) {
            System.out.print("    ");
        }

        for (LocalDate date = firstDay; !date.isAfter(lastDay); date = date.plusDays(1)) {
            int dayOfMonth = date.getDayOfMonth();
            System.out.printf("%2d", dayOfMonth);

            // 줄 바꿈 처리 및 요일 출력
            if (date.getDayOfWeek().getValue() == 6) { // 토요일일 때 줄 바꿈
                System.out.println();
            } else {
                System.out.print("  ");
            }
        }
        // 스케너 닫기
        scanner.close();
    }
}

```
