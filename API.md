# LinqExpressionsMapper
**LinqExpressionsMapper** is LINQ extensions library for EntityFramework and other .NET LINQ ORMs.
Here is sample project [LinqExpressionsMapper.Samples](https://github.com/esolCrusador/LinqExpressionsMapper.Samples)
You can find more info in [wiki](https://github.com/esolCrusador/LinqExpressionsMapper/wiki).
Project is available on [nuget.org](https://www.nuget.org/packages/LinqExpressionsMapper).

## API

1. **Register** 
<br/>
`Mapper.Register(/*IPropertiesMapper<TSource, TDest>*/mapper);` or `Mapper.Register(/*ISelectExpression<TSource, TDest>*/mapper);` or `Mapper.Register(/*IDynamicSelectExpression<TSource, TDest>*/mapper);`
<br/>
   Registers PropertiesMapper or SelectExpression, registered Mapping Delegates and Projection Expressions can be used later.
2. ## RegisterAll
`Mapper.RegisterAll(/*IMultipleMappings*/mapper);`
   Registers all implemented `IPropertiesMapper<TSource,TDest>` of mapper.