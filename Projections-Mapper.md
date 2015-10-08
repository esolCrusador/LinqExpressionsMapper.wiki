Projections Mapper. Projections mapping is concept of projection Select Expressions reusing. Using this library you can cache Select Expressions, and combine them in different ways: Inherit base projection expression, Inherit member init, Reuse complex member initialization, Reuse complex collection member initialization.

The main idea of mapper is to store projection expressions. The main idea of Expression extensions is to combine 2 expressions into one by different way.

To store projection expression in cache we need to implement `ISelectExpression<TSource, TDest>` interface and use `Mapper.Register<>()` method or `Mapper.ResolveSelect<TSource, TDest>()` (`MapperLinqSelectExtension.ResolveSelect<>` calls `Mapper.ResolveSelect<TSource, TDest>()` inside). In case when `TDest` implements `ISelectExpression<TSource, TDest>` **Mapper** automatically creates instance of `TDest` class, calls `GetExpression<>()`, and saves received expression into cache.
Most basic example of `ISelectExpression<>()` is described in [SimpleSelect example class](https://github.com/esolCrusador/LinqExpressionsMapper.Samples/blob/master/LinqExpressionsMapper.Samples/AllExamples/SimpleSelect.cs).

        public class StudentModel:ISelectExpression<Student, StudentModel>
        {
            public int StudentId { get; set; }

            public string StudentName { get; set; }
            public Expression<Func<Student, StudentModel>> GetSelectExpression()
            {
                return student => new StudentModel
                {
                    StudentId = student.ID,
                    StudentName = student.FirstMidName + " " + student.LastName
                };
            }
        }
...
        
        {
            var students = context.Students.ResolveSelect<Student, StudentModel>().ToList();
        }

Methods group `.ResolveSelect<TSource, TDest>()` is used when `TDest` implements `ISelectExpression<TSource, TDest>`. In case when `TDest` does not implement this interface we need to register mapping class manually `Mapper.Register(new Resolver());` and to use `MapperLinqSelectExtension.ResolveSelectExternal<>()` or `Mapper.GetExternalExpression<>()`.

To see most of examples you can browse [AllExamples folder](https://github.com/esolCrusador/LinqExpressionsMapper.Samples/tree/master/LinqExpressionsMapper.Samples/AllExamples) of [LinqExpressionsMapper.Samples project](https://github.com/esolCrusador/LinqExpressionsMapper.Samples).

### Projection expression extension.
To extend one **projection expression** with others we have [4 methods for reuse](https://github.com/esolCrusador/LinqExpressionsMapper/blob/master/src/LinqExpressionsMapper/Extensions/LinqExpression/ClassBehaviourExpressionExtensions.cs).

`InheritInit<>(this Expression<> init, Expression<> baseInit)` - Combines two Projection expressions into one. Projection of child class is extended with Projection of entity (base entity) on base class. Projection of members initialized in baseInit expression and not not initialized in init expression will be copied.

`InheritInit<>(this Expression<> init, Expression<> entityMember, Expression<> baseInit)` - Combines two Projection expressions into one in case when result Projection is build from two entity types. Target projection expression is extended with projection of entityMember to baseClass. Projection members initialized in baseInit expression but not initialized in init expression will be copied.

You can [see examples here](https://github.com/esolCrusador/LinqExpressionsMapper.Samples/blob/master/LinqExpressionsMapper.Samples/AllExamples/InitInheritanceExample.cs).

`AddMemberInit<>(this Expression<> init, Expression<> sourceMember, Expression<> member, Expression<> memberInit)` -  Adds Target member initialization from sourceMember using memberInit projection expression.

`AddMemberInit<>(this Expression<> init,
            Expression<IEnumerable<>> sourceMember,
            Expression<IEnumerable<>> member,
            Expression<> memberInit)` - Adds Target Enumerable member initialization from Enumerable sourceMember using memberInit projection expression.

`AddMemberInit<>(this Expression<> init,
            Expression<> member,
            Expression<> memberInit)` - Adds Target member initialization from Entity using memberInit projection expression.

You can [see examples here](https://github.com/esolCrusador/LinqExpressionsMapper.Samples/blob/master/LinqExpressionsMapper.Samples/AllExamples/MemberInitExample.cs).