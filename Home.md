Welcome to the Vishnu-Vardhan-Reddy wiki!


**************

package automation;

import org.openqa.selenium.WebDriver;
	import org.openqa.selenium.firefox.FirefoxDriver;
public class FirstTestCase {

	public static void main(String[] args) {
	
		WebDriver driver = new FirefoxDriver();
		driver.get("http://google.com");
		System.out.println(driver.getTitle());
		driver.close();
		}
		}

************

package selinium;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;

public class Testing {

	

	public static void main(String[] args) {
		

		
		        // declaration and instantiation of objects/variables
		        WebDriver driver = new FirefoxDriver();
		        String baseUrl = "http://newtours.demoaut.com";
		        String expectedTitle = "Welcome: Mercury Tours";
		        String actualTitle = "";

		        // launch Firefox and direct it to the Base URL
		        driver.get(baseUrl);

		        // get the actual value of the title
		        actualTitle = driver.getTitle();

		        /*
		         * compare the actual title of the page witht the expected one and print
		         * the result as "Passed" or "Failed"
		         */
		        if (actualTitle.contentEquals(expectedTitle)){
		            System.out.println("Test Passed!");
		        } else {
		            System.out.println("Test Failed");
		        }
		       
		        //close Firefox
		        driver.close();
		       
		        // exit the program explicitly
		        System.exit(0);
		    }

*****************
package pack1;

import java.util.Set;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;



public class MultipleWindow {

public static void main(String[] args){
	WebDriver driver = new FirefoxDriver();
	driver.get("https://www.irctc.co.in/eticketing/loginHome.jsf");
	//saving irctc window 
	String mainWindow = driver.getWindowHandle();
	//saving all the popups
	Set<String> popups = driver.getWindowHandles();
	for(String window: popups) //foreach loop
	{
		driver.switchTo().window(window);
		driver.findElement(By.xpath(".//*[@id='demon_content']/div[2]/input")).click();
	}
	driver.findElement(By.xpath(".//*[@id='loginFormId']/div[1]/div[4]/div/ul/li[4]/a")).click();
	Set<String> popup = driver.getWindowHandles();
	for(String window: popup) //foreach loop
	{
		driver.switchTo().window(window);
		System.out.println(driver.getTitle());
	}
	
	//switching back to main window
	driver.switchTo().window(mainWindow);
	driver.findElement(By.id("usernameId")).sendKeys("Lavanya");
	driver.quit();
}
	
}

*******
package pack1;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.firefox.FirefoxProfile;

public class ChangingLanguage {
//******this doesn't work for internet explorer 
public static void main(String[] args) {
	//for Firefox
	
	FirefoxProfile fireFoxProfile = new FirefoxProfile();
	// setting language to telugu using firefoz profile
	fireFoxProfile.setPreference("intl.accept_languages", "te");
	WebDriver driver = new FirefoxDriver(fireFoxProfile);
	driver.get("https://www.facebook.com/");
	
}
}


********** For Chrome ******

package pack1;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;


public class UsingChromeDriver {
	//install chrome driver from http://www.seleniumhq.org/download/
	

	public static void main(String[] args) {
		//change the path below 
		System.setProperty("webdriver.chrome.driver", "C:\\selenium\\chromedriver.exe");
		//doesn't work with new chrome version 55.0.2883.87
		WebDriver driver = new ChromeDriver();
		driver.get("http://automationpractice.com/index.php");
		
	}

}

*****
