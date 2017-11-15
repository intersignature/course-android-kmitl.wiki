# สิ่งที่ได้เรียนรู้
สร้าง Unit test โดยใช้ android studio

# ตัวอย่างโค๊ดTest

```
@Test(expected = EmailPatternIsValidRule.class)
    public void emailIsInvalidPattern() throws EmailPatternIsValidRule, EmailIsEmptyRule {
        String email = "acsscsc.scsc@scsc";
        UserSetting userInfo = new UserSetting("" , email);
        EmailValidation emailValidation = new EmailValidation(userInfo);
        emailValidation.emailPattern();
    }
```

```
@Test
    public void userSettingTestGetterAndSetter() throws Exception {
        String name = "atomiz";
        String email = "atomiz@abc.com";
        UserSetting userSetting = new UserSetting(name, email);
        assertEquals("atomiz", userSetting.getUserNameInput());
        assertEquals("atomiz@abc.com", userSetting.getEmailInput());

        String name1 = "atomizNewInput";
        String email1 = "atomizNewInput@abcNew.com";
        userSetting.setUserNameInput(name1);
        userSetting.setEmailInput(email1);
        assertEquals("atomizNewInput", userSetting.getUserNameInput());
        assertEquals("atomizNewInput@abcNew.com", userSetting.getEmailInput());
    }
```