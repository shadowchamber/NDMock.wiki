# Installation

## Git clone

The fastest way to start using this module is to clone it from git into AOSService\PackagesLocalDirectory

On cloud hosted environments AOSService is usually on disk k: so open command line and run commands:

    k:
    cd k:\AOSService\PackagesLocalDirectory
    git clone https://github.com/shadowchamber/NDMock.git

On self hosted VHD environments AOSService is usually on disk c: so open command line and run commands:

    c:
    cd c:\AOSService\PackagesLocalDirectory
    git clone https://github.com/shadowchamber/NDMock.git

Then open visual studio and build module NDMock

## Deployable package

Alternatively you can install latest deployable package from [releases](https://github.com/shadowchamber/NDMock/releases)

# Example usage

Let's imagine we have some class ExampleCalcClass for calculation which required by ExampleClass where we use it

    public interface IExampleCalc
    {
        int someMethod(int _a, int _b){}
    }

    public class ExampleCalcClass implements IExampleCalc
    {
        int someMethod(int _a, int _b)
        {
            return _a - _b;
        }
    }

    public class ExampleClass
    {
        private IExampleCalc calc;

        public void new(IExampleCalc _calc)
        {
            calc = _calc;
        }

        int someUsage(int _a, int _b)
        {
            return calc.someMethod(_a, _b) + 10;
        }

        public static void main(Args _args)
        {
            ExampleCalcClass calc = new ExampleCalcClass();
            ExampleClass example = new ExampleClass(calc);
        }
    }

When you need to create unit test for ExampleClass you need to create mock object to test only ExampleClass so we create mock class of ExampleCalcClass using NDMock

    public class ExampleCalcClassMock implements IExampleCalc
    {
        private static MockMethodListND mockData;

        public void new()
        {
            mockData = MockMethodListND::checkCreate(mockData);
        }

        public static MockMethodListND getMockData()
        {
            return mockData;
        }

        public static void begin()
        {
            mockData = null;
        }

        public static void end()
        {
            mockData = null;
        }

        public int someMethod(int _a, int _b)
        {
            return mockData.call(methodStr(ExampleCalcClassMock, someMethod))
                .withArg(identifierStr(_a), _a)
                .withArg(identifierStr(_b), _b)
                    .getResult();
        }
    }

Now we can create unit test for the ExampleClass

    [SysTestTarget(classStr(ExampleClass)), 
     SysTestCaseAutomaticNumberSequences]
    public class ExampleClassTest extends SysTestCase
    {
        public void test_someUsage()
        {
            // Arrange
            IExampleCalc calc = new ExampleCalcClassMock();
            ExampleCalcClassMock::begin();
            ExampleCalcClassMock::getMockData()
                .method(methodStr(IExampleCalc, someMethod))
                .setResult(5);

            ExampleClass example = new ExampleClass(calc);

            // Act
            int result = example.someUsage(10, 5);

            // Assert
            this.assertEquals(15, result);

            ExampleCalcClassMock::end();
        }
    }
