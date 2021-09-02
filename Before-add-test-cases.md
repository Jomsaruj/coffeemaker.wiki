The following JaCoCo test report is generated `BEFORE` add more test case

<img width="783" alt="cov1" src="https://user-images.githubusercontent.com/59832457/131861518-788be532-7920-466a-8429-7dedbfb363ea.png">

As you can see unit test for `CoffeeMaker` class cover only 96% of all instruction and cover only 83% of all branches. Here are some more details about that.

<img width="1016" alt="cov1 1" src="https://user-images.githubusercontent.com/59832457/131862269-4e3bf345-8a34-4242-86c2-76eba3c1a26e.png">

Area where my test is not cover is in method `makeCoffee(int, int)`. I have to add one more test case to test the situation that user purchase non-exist recipe. 

On the other hand, unit test for class `Inventory` cover 100% of all instruction, but it cover only 84% of all branches.

<img width="1016" alt="cov1 2" src="https://user-images.githubusercontent.com/59832457/131863442-9762465e-671f-4578-8c1a-24288aaab170.png">

Area where my test is not cover is in method `set`. I have to add one more test case to test the situation that user want to set all inventory equal to 0