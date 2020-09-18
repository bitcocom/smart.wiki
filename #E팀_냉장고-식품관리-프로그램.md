### - 냉장고 식품관리 프로그램을 만들려고한다.

식품은 제품명, 가격, 제조사, 유효기간을 가지고 있다.
식품이라는 데이터 타입을 클래스로 설계(DTO)하고 냉장고에 저장된 5개의 식품정보를 저장하고
출력하는 프로그램을 작성하시오.

제출일 - 2020.9월20일(일요일 오후 6시까지)

제출처 - bitcocom@empas.com

제출방법 - [소스코드]를 메모장이나 워드에 작성하여 파일로 제출

### - 제출소스 코드 -
public class foodDTO{
	
	// 1. 속성정의 및 정보은닉(캡슐화)
	private String name;
	private int price;
	private String manufac;
	private int date;
	
	// 2. 명시적으로 디폴트 생성자 메소드 만들기
	public foodDTO() {
	}
	
	// 3. 초기화 시킬 생성자 메소드 만들기
	public foodDTO(String name, int price, String manufac, int date) {
		this.name = name;
		this.price = price;
		this.manufac = manufac;
		this.date = date;
	}

	// 4. getter,setter 메소드 만들기
	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public int getPrice() {
		return price;
	}

	public void setPrice(int price) {
		this.price = price;
	}

	public String getManufac() {
		return manufac;
	}

	public void setManufac(String manufac) {
		this.manufac = manufac;
	}

	public int getDate() {
		return date;
	}

	public void setDate(int date) {
		this.date = date;
	}

	// 5. (toString())메소드 만들기
	public String toString() {
		return "foodDTO [name=" + name + ", price=" + price + ", manufac=" + manufac + ", date=" + date + "]";
	}
}


***

public class main{

	public static void main(String[] args) {
		
		//1. 5개의 변수를 가지는 하나의 배열로 정의
		foodDTO[] FOOD = new foodDTO[5];
		
		//2. 각 변수를 객체로써 생성
		FOOD[0] = new foodDTO("신라면", 1500, "농심", 220527);
		FOOD[1] = new foodDTO("삼양라면", 1100, "삼양", 240407);
		FOOD[2] = new foodDTO("진라면", 900, "오뚜기", 251128);
		FOOD[3] = new foodDTO("팔도비빔면", 1000, "팔도", 230115);
		FOOD[4] = new foodDTO("꽃게짬뽕", 1200, "풀무원", 220327);
		
		//3. 5개의 각 객체가 가지는 총 데이터를 출력하는 메소드 호출
		totalfood(FOOD);

	}
		//4. for문을  통해 배열 내 5개의 객체의 각 총합 데이터를 출력하는 메소드 정의 
	public static void totalfood(foodDTO[] FOOD) {
		for(int i = 0; i < FOOD.length; i++) {
			System.out.println(FOOD[i].toString());
		}
	}
}