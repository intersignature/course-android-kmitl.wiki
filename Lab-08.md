# Espresso

Espresso เป็น Testing Framework อีกตัวหนึ่งที่ทางทีมงาน Android ได้พัฒนาขึ้นเพื่อเป็นเครื่องมือให้เหล่านักพัฒนา จะได้ทดสอบ Application ที่ตัวเองพัฒนาได้ง่ายขึ้น เพราะในการ Test UI การทำงานของ App นั้นแต่ก่อนต้องมานั่งกดตาม step ว่าแต่ละการทำงานของ UI ส่วนต่างๆทำงานถูกต้องหรือไม่ แต่เจ้า Espresso นี้จะเป็น Testing UI ที่ทำให้นักพัฒนาสามารถกำหนด step การกดปุ่ม key ค่าต่างๆแล้วเป็นไปตาม step หรือไม่ ซึ่งทำให้ลดเวลาในการ test ui ไปได้มากเลยทีเดียว

# Coding

``` 
@Test
    public void TestCase1() {
        /*
        input Name = null, Age = null then press "ADDED" button
        if true app will have text popup and text is "Please Enter user info"
        */
        onView(withId(R.id.editTExtName)).perform(replaceText(""), closeSoftKeyboard());
        SystemClock.sleep(500);
        onView(withId(R.id.editTextAge)).perform(replaceText(""), closeSoftKeyboard());
        SystemClock.sleep(500);
        onView(allOf(withId(R.id.buttonAdded), withText("ADDED"))).perform(click());
        SystemClock.sleep(500);
        onView(withText("Please Enter user info")).check(matches(isDisplayed()));
        SystemClock.sleep(500);
    }
```

 OR

```
@Test
    public void TestCase6() {
        /*
        input Name = Ladarat, Age = 20 then press "ADDED" button then press "GO TO LIST" button
        if true view will change to new view and have "Name : Ladarat\nAge : 20" on 2nd listview"
        */

        // add Name = Ying, Age = 20
        onView(withId(R.id.editTExtName)).perform(replaceText("Ying"), closeSoftKeyboard());
        SystemClock.sleep(500);
        onView(withId(R.id.editTextAge)).perform(replaceText("20"), closeSoftKeyboard());
        SystemClock.sleep(500);
        onView(allOf(withId(R.id.buttonAdded), withText("ADDED"))).perform(click());
        SystemClock.sleep(500);
        // add Name = Ladarat, Age = 20
        onView(withId(R.id.editTExtName)).perform(replaceText("Ladarat"), closeSoftKeyboard());
        SystemClock.sleep(500);
        onView(withId(R.id.editTextAge)).perform(replaceText("20"), closeSoftKeyboard());
        SystemClock.sleep(500);
        onView(allOf(withId(R.id.buttonAdded), withText("ADDED"))).perform(click());
        SystemClock.sleep(500);
        // click "GO TO LIST" button and check test condition
        onView(allOf(withId(R.id.buttonGotoList), withText("GO TO LIST"))).perform(click());
        SystemClock.sleep(500);
        onView(withRecyclerView(R.id.list).atPositionOnView(1, R.id.textName)).check(matches(withText("Ladarat")));
        SystemClock.sleep(500);
        onView(withRecyclerView(R.id.list).atPositionOnView(1, R.id.textAge)).check(matches(withText("20")));
        SystemClock.sleep(500);
    }
```