Nutze das Testframework [jUnit](http://junit.org/), um deine Mathe-Apps zu testen.

Folgende Bibliotheken werden dazu benötigt (Stand JUnit 4.12)
* [junit.jar](http://search.maven.org/remotecontent?filepath=junit/junit/4.12/junit-4.12.jar) 
* [hamcrest-core.jar](http://search.maven.org/remotecontent?filepath=org/hamcrest/hamcrest-core/1.3/hamcrest-core-1.3.jar)

**Pseudocode zum Test**

	public class MathAppTest {
		
		@Test
		public void testAdd(){
			App addApp = new AddApp();
			
			Assert.assertEquals(4, addApp.calculate(1,3));
			Assert.assertEquals(4, addApp.calculate(2,2));
			Assert.assertEquals(4, addApp.calculate(5,-1));
			 
			try{
					add.rechne(new String[]{"add", "a", "b"});
			}catch(Exception e){
				// Okay
			}
		}
	}