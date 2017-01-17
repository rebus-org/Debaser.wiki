Out-of-the-box you can have properties with the following well-known .NET types:

* `bool` => `SqlDbType.Bit`
* `byte` => `SqlDbType.TinyInt`
* `short` => `SqlDbType.SmallInt`
* `int` => `SqlDbType.Int`
* `long` => `SqlDbType.BigInt`
* `float` => `SqlDbType.Decimal`
* `double` => `SqlDbType.Decimal`
* `decimal` => `SqlDbType.Decimal`
* `string` => `SqlDbType.NVarChar`
* `DateTime` => `SqlDbType.DateTime`
* `DateTimeOffset` => `SqlDbType.DateTimeOffset`
* `Guid` => `SqlDbType.UniqueIdentifier`

# How can custom types be supported?

Let's pretend that you have coded a proper `Date` [value type](https://en.wikipedia.org/wiki/Value_object), which you are using in a model like this:

    class CurrencyCrossRates
    {
        public CurrencyCrossRates(Date date, string @base, string quote, decimal rate)
        {
            Date = date;
            Base = @base;
            Quote = quote;
            Rate = rate;
        }

        [DebaserKey]
        public Date Date { get; }

        [DebaserKey]
        public string Base { get; }

        [DebaserKey]
        public string Quote { get; }

        public decimal Rate { get; }
    }

where the `Date` type looks like this (equality implementation and comparison operators omitted for brevity):

    class Date
    {
        public Date(int year, int month, int day)
        {
            Year = year;
            Month = month;
            Day = day;
        }

        public int Year { get; }
        public int Month { get; }
        public int Day { get; }
    }

Obviously, the `Date` type is not a common BCL type and it does not have a clear match among the data types available in SQL Server. Therefore, we write a custom mapper that is capable of roundtripping values of this type, also providing information about which type of column to create in SQL Server - the mapper looks like this:

    class DateMapper : IDebaserMapper
    {
        public SqlDbType SqlDbType => SqlDbType.DateTime;
        public int? SizeOrNull => null;
        public int? AdditionalSizeOrNull => null;

        public object ToDatabase(object arg)
        {
            var date = (Date)arg;
            return new DateTime(date.Year, date.Month, date.Day);
        }

        public object FromDatabase(object arg)
        {
            var dateTime = (DateTime)arg;
            return new Date(dateTime.Year, dateTime.Month, dateTime.Day);
        }
    }

and is utilized by adding `[DebaserMapper(typeof(DateMapper))]` to the property, like so:

    class CurrencyCrossRates
    {
        public CurrencyCrossRates(Date date, string @base, string quote, decimal rate)
        {
            Date = date;
            Base = @base;
            Quote = quote;
            Rate = rate;
        }

        [DebaserKey]
        [DebaserMapper(typeof(DateMapper))]
        public Date Date { get; }

        [DebaserKey]
        public string Base { get; }

        [DebaserKey]
        public string Quote { get; }

        public decimal Rate { get; }
    }

When this is done, we can safely roundtrip `Date` value which will be mapped back and forth to `SqlDbType.DateTime` as needed.