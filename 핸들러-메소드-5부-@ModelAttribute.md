### @ModelAttribute의 다른 용법
- @RequestMapping을 사용한 핸들러 메소드의 아규먼트에 사용하기 (이미 살펴 봤습니다.) 
- @Controller 또는 @ControllerAdvice (이 애노테이션은 뒤에서 다룹니다.)를 사용한 클래스에서 모델 정보를 초기화 할 때 사용한다.
- @RequestMapping과 같이 사용하면 해당 메소드에서 리턴하는 객체를 모델에 넣어 준다. 
  - RequestToViewNameTranslator
    > 요청 시 사용된 URI를 return 할 뷰이름으로 변환해서 사용한다.
    - 일반적인 경우
    ```java
        @GetMapping("/events/form/name")
        public String eventsFormName(Model model) {
            model.addAttribute("event", new Event());
            return "/events/form-name";
        }
    ```
    - @ModelAttribute를 사용한 경우
    ```java
        @GetMapping("/events/form/name")
        @ModelAttribute
        public Event eventsFormName() {
            return new Event();
        }
    ```

### @ModelAttribute 메소드
```java
@ModelAttribute
public void subjects(Model model) {
  model.addAttribute("subjects", List.of("study", "seminar", "hobby", "social")); 
}
```

### 참고:
- [Spring - @ModelAttribute의 다른 사용법](https://ncucu.me/52)  
- [RequestBody, ModelAttribute, RequestParam이란?](https://mangkyu.tistory.com/72)