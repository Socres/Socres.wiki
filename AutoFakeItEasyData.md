###AutoFakeItEasyData
When using this attribute on a test method, all parameters of the method will be instantiated automatically by FakeItEasy.
In the example below, sampleService will be an instance of a class implementing ISampleService.
Both value and returnValue will be random generated strings.

```csharp
[Theory]
[AutoFakeItEasyData]
public void SampleProvider_ExecuteWithParam_Succeeds(
    ISampleService sampleService,
    string value,
    string returnValue)
{
    A.CallTo(() => sampleService.CanExecute)
        .Returns(true);
    A.CallTo(() => sampleService.ExecuteWithParam(value))
        .Returns(returnValue);

    var sampleProvider = new SampleProvider(sampleService);
    var actual = sampleProvider.ExecuteSampleWithParam(value);

    A.CallTo(() => sampleService.ExecuteWithParam(A<string>.Ignored))
        .MustHaveHappened(Repeated.Exactly.Once);
    Assert.Equal(returnValue, actual);
}
```