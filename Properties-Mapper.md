## Properties Mapper.
Properties Mapper is concept of exact object to object mapping by raw code. Because we consider AutoMapper behavior as very unclear.
Properties Mapper allows to see exact mapping acions and to debug them and get exact stack trace of errors.

To use property mapper you need to implement `IPropertiesMapper<TSourceModel, TTargetModel>` interface.

[Here is example of mapper implementation](https://github.com/esolCrusador/LinqExpressionsMapper.Samples/blob/master/LinqExpressionsMapper.Samples/Models/EnrollmentModel.cs)

    public class EnrollmentModel : IPropertiesMapper<Enrollment, EnrollmentModel>
    {
        public int EnrollmentId { get; set; }
        public Grade? Grade { get; set; }

        public void MapProperties(Enrollment source, EnrollmentModel dest)
        {
            dest.EnrollmentId = source.EnrollmentID;
            dest.Grade = source.Grade;
        }

        public override string ToString()
        {
            return "EnrollmentId: " + EnrollmentId + " " + "Grade: " + Grade.ToString();
        }
    }

[And then you have 2 ways of Mapper using](https://github.com/esolCrusador/LinqExpressionsMapper.Samples/blob/master/LinqExpressionsMapper.Samples/Program.cs):

1. Single object mapping:
`    var enrollments = ctx.Enrollments.ToList();`

    `var enrollmentModel = Mapper.Map<Enrollment, EnrollmentModel>(enrollments[0]);`

2. Multiply objects mapping:

    `var enrollmentModels = enrollments.MapSelect<Enrollment, EnrollmentModel>().ToList();`