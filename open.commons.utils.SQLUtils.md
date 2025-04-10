# [open.commons.utils.SQLUtils](https://github.com/open-commons/open-commons-core/blob/2.1.0-SNAPSHOT/src/main/java/open/commons/core/utils/SQLUtils.java)

테스트 클래스.
```java
    public static class C {
        private String name;
        private String tel;

        @ColumnValue(column = "name") // 컬럼명 정의
        public String getName() {
            return name;
        }

        @ColumnValue("tel") // 컬럼명 정의
        public String getTel() {
            return tel;
        }

        @ColumnDef(name = "name", type = String.class)
        public void setName(String name) {
            this.name = name;
        }

        @ColumnDef(name = "tel", type = String.class)
        public void setTel(String tel) {
            this.tel = tel;
        }
    }
}

```

**ResultSet을 이용해서 동적으로 엔터티 객체 생성하기**
```java
...
    ResultSet rs = {your-code};
    C c = SQLUtils.newInstance(C.class, rs);
...
```

**2개의 객체에서 서로 다른 컬럼 정보 찾기**
```java
...
    public static void main(String[] args) {

        C c1 = new C();
        c1.setName("1");
        c1.setTel("1");

        C c2 = new C();
        c2.setName("2");
        c2.setTel("2");

        Map<String, TwoValueObject<Object, Object>> diff = SQLUtils.findDifferences(c1, c2);

        System.out.println(diff);

    }
...
```

