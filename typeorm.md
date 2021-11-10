# orm이란?

Object Relational Mapping 한국어로 객체-관계 맵핑이다.

객체와 데이터베이스 시스템을 맵핑해주는 라이브러리이다.

## 참고

orm의 종류가 너무 다양해서 그 중 하나인 typeORM만 설명하기로 한다.

## 왜 필요할까?

데이터베이스는 기존부터 코드와 호환가능성을 두고 만들어진것이 아니라서 코드에서 데이터베이스를 사용하려면 직접 쿼리를 작성해서 데이터를 가져와야한다.

orm은 데이터베이스테이블과 객체를 맵핑할 수 있기때문에 코드로 데이터베이스를 읽거나 수정할 수 있다.

## 동작과정

mysql 연결 드라이버와 같은 드라이버들이 있다.

데이터베이스 드라이버에서는 sql쿼리를 작성해서 데이터베이스에 넘기고 데이터베이스로부터 응답을 받게된다.

ORM은 사용자가 코드로 작성한 문법을 sql 쿼리로 바꿔서 데이터베이스로부터 데이터를 가져올 수 있도록 도와준다.

![Untitled](https://user-images.githubusercontent.com/87360898/141167556-69a03c99-552b-45cb-ab5f-75fc30f9a347.png)

![Untitled (1)](https://user-images.githubusercontent.com/87360898/141167692-3613a514-65cd-4aca-97aa-8f5ee0748e09.png)

[https://github.com/typeorm/typeorm/tree/master/src/driver](https://github.com/typeorm/typeorm/tree/master/src/driver)

## Entity란?

## 데코레이터

## Active Record VS Data Mapper

참고 : [https://talentwilshowitself.tistory.com/entry/Active-Record-vs-Data-Mapper](https://talentwilshowitself.tistory.com/entry/Active-Record-vs-Data-Mapper)

자료를 찾아보다 typeORM에서 사용하는 패턴에 대해서 알게되었다.

### Active Record

```jsx
import {Entity, PrimaryGeneratedColumn, Column} from "typeorm";

@Entity()
export class User extends BaseEntity { 

    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    firstName: string;

    @Column()
    lastName: string;

    @Column()
    isActive: boolean;

		static findByName(name: string){
			return this.createQueryBuilder("user")
				.where("user.name = :name", { name })
				.getMany();
		}

}

const user = new User();
user.name = "Wizi";
await user.save();

const wizi = await User.findByName({ name : Wizi });
```

Active 방식은 클래스의 객체를 만들고 만들어진 객체를 이용해서 읽기, 저장, 삭제를 실행한다.

Active 방식을 사용할때 BaseEntity를 상속받아 사용하는데 내부적으로 Repository의 메소드를 가지고 있다.

Repository는 Data Mapping에서 사용...

### Data Mapper

```jsx
import {Entity, PrimaryGeneratedColumn, Column} from "typeorm";

@Entity()
export class User {

    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    firstName: string;

    @Column()
    lastName: string;

    @Column()
    isActive: boolean;

}

const userRepository = connection.getRepository(User); 

const user = new User();
user.name = "Wizi";
await userRepository.save(user);

const wizi = await userRepository.find({ name : "Wizi" });

```

Active Record와는 다르게 Repository가 추가 되었다.

User entity에 접근하기 위해 getRepository를 사용한다.

### 둘 중에 어떤방식을 선택해야 하는가?

Active record : 소규모 앱에서 심플하게 작성할 때 주로 사용하면 좋다.

Data Mapper : 대규모 앱에서 보다 효과적이다.

어느것을 선택하던 자유....

참고 : [https://yceffort.kr/2021/07/dont-use-nodjs-orm](https://yceffort.kr/2021/07/dont-use-nodjs-orm)