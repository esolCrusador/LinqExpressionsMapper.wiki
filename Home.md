# LinqExpressionsMapper
**LinqExpressionsMapper** is LINQ extensions library for EntityFramework and other .NET LINQ ORMs.
Project is available on [nuget.org](https://www.nuget.org/packages/LinqExpressionsMapper).
Here is sample project [LinqExpressionsMapper.Samples](https://github.com/esolCrusador/LinqExpressionsMapper.Samples).

Have you ever desired to write Entity Framework LINQ expressions in such way: 

        Expression<Func<Course, CourseFullModel>> courseFullSelect = 
            course => new CourseFullModel
            {
                CourseId = course.CourseID,
                this = BaseInitExpression(course),
                Enrollments = course.Enrollments
                     .Select(enrollment=>SelectEnrollmentExpression(enrollment)),
                CourseDepartment = SelectCourseDepartmentExpression(course)
            }

inheriting fields initialization (**BaseInitExpression**) from some basic expression, reusing some other fields initialization (**SelectEnrollmentExpression**), reusing some complex objects initialization (**SelectCourseDepartmentExpression**),
just using previous expression and inheriting base class expressions and generating some expressions based on class? We found a **way** to achieve such functionality!

Main idea of this project is to make clear and usable Mapper class. Mapper supports **properties mapping** and **projections LINQ mapping**. 

* To use **properties mapping** you need to implement `IPropertiesMapper<TSourceModel, TTargetModel>` and then use it via `Mapper.Map<>()` method or `MapperLinqSelectExtension.MapSelect<>()` (in case of calling of `IEnumerable Select<>()`) method. [You can find more info in Properties Mapper wiki page](https://github.com/esolCrusador/LinqExpressionsMapper/wiki/Properties-Mapper).

* To use **projections mapping** you need to implement `ISelectExpression<TSource, TDest>` interface and then use it via `Mapper.GetExpression<>()` or `Mapper.GetExternalExpression<>()` is case of receiving of expression, and `MapperLinqSelectExtension.ResolveSelect<>(this IQuerable<>)` or `MapperLinqSelectExtension.ResolveSelectExternal<>(this IQuerable<>)` in case of calling of `IQuerable Select<>`.
[You can find more info in Projections Mapper wiki page](https://github.com/esolCrusador/LinqExpressionsMapper/wiki/Projections-Mapper).

**Projection LINQ Expressions** reusage example.
For example we have 3 Expressions which we used in other points of project:

        Expression<Func<Course, CourseModel>> courseSelect =
            course => new CourseModel
            {
                CourseId = course.CourseID,
                Title = course.Title,
                Credits = course.Credits
            };
        Expression<Func<Enrollment, EnrollmentBaseModel>> enrollmentSelect = 
            enrollment => new EnrollmentBaseModel
            {
                EnrollmentId = enrollment.EnrollmentID,
                Grade = enrollment.Grade
            };
        Expression<Func<Student, StudentModel>> studentSelect = 
            student => new StudentModel
            {
                StudentId = student.ID,
                FirstMidName = student.FirstMidName,
                LastName = student.LastName
            };

and we need to get such expression:

        Expression<Func<Course, CourseFullModel>> courseFullSelect = 
            course => new CourseFullModel
            {
                CourseId = course.CourseID,
                Title = course.Title,
                Credits = course.Credits,
                Enrollments = course.Enrollments.Select(
                    enrollment => new CourseEnrollmentModel
                    {
                        EnrollmentId = enrollment.EnrollmentID,
                        Grade = enrollment.Grade,
                        GradeString = enrollment.Grade == null
                            ? null
                            : enrollment.Grade == Grade.A ? Grade.A.ToString()
                            : enrollment.Grade == Grade.B ? Grade.B.ToString()
                            : enrollment.Grade == Grade.C ? Grade.C.ToString()
                            : enrollment.Grade == Grade.D ? Grade.D.ToString()
                            : enrollment.Grade == Grade.F ? Grade.F.ToString()
                            : null,

                        Student = new StudentModel
                        {
                            FirstMidName = enrollment.Student.FirstMidName,
                            LastName = enrollment.Student.LastName,
                            StudentId = enrollment.Student.ID
                        }
                    })
            }
As you can see required expression is composed from 3 previous expressions and also it contains Enum to String projection. In base LINQ Expressions usage we can't reuse previous Expressions. But using LinqExpressionsMapper library we have ability to reuse previous expressions and automatically generate final select expression.

    Expression<Func<Enrollment, CourseEnrollmentModel>> enrollmentWithStudentsSelect =
        enrollment => new CourseEnrollmentModel
        {
        };

    enrollmentWithStudentsSelect = enrollmentWithStudentsSelect.InheritInit(enrollmentSelect);

    enrollmentWithStudentsSelect = enrollmentWithStudentsSelect.AddMemberInit(
        enrollmentEntity => enrollmentEntity.Student,
        enrollmentModel => enrollmentModel.Student,
        studentSelect
        );

    enrollmentWithStudentsSelect = enrollmentWithStudentsSelect.AddMemberInit(
        enrollmentEntity => enrollmentEntity.Grade,
        enrollmentModel => enrollmentModel.GradeString,
        EnumExpressionExtensions.GetEnumToStringExpression<Grade?>(grade => grade.ToString())
        );

    Expression<Func<Course, CourseFullModel>> courseFullSelect =
        course => new CourseFullModel
        {
        };
    courseFullSelect = courseFullSelect.InheritInit(courseSelect);

    courseFullSelect = courseFullSelect.AddMemberInit(
        courseEntity => courseEntity.Enrollments,
        courseModel => courseModel.Enrollments,
        enrollmentWithStudentsSelect
        );



As a result `courseFullSelect.ToString()` shows us next generated expression:

    course => new CourseFullModel()
    {
        CourseId = course.CourseID,
        Title = course.Title,
        Credits = course.Credits,
        Enrollments = course.Enrollments.Select(
            enrollment => new CourseEnrollmentModel()
            {
                EnrollmentId = enrollment.EnrollmentID,
                Grade = enrollment.Grade,
                Student = new StudentModel()
                {
                    StudentId = enrollment.Student.ID,
                    FirstMidName = enrollment.Student.FirstMidName,
                    LastName = enrollment.Student.LastName
                },
                GradeString = IIF((enrollment.Grade == null), null,
                    IIF((enrollment.Grade == A), "A", IIF((enrollment.Grade == F), "F",
                        IIF((enrollment.Grade == D), "D", IIF((enrollment.Grade == C), "C",
                            IIF((enrollment.Grade == B), "B", null))))))
            })
    };

[You can see full example code here](https://github.com/esolCrusador/LinqExpressionsMapper.Samples/tree/master/LinqExpressionsMapper.Samples/AllExamples/ExpressionsCombinationExample.cs).
Combination logic seems to be complicated, but we didn't copy paste any part of projection expression code, just raw reuse. Btw expressions combination complexity can be reduced by `ISelectExpression<>`, `Mapper` usage.

To see more info about expression reuse visit [Projection Expressions wiki page](https://github.com/esolCrusador/LinqExpressionsMapper).