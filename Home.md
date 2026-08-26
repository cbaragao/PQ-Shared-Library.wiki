# PQ Shared Library

Welcome to the official documentation for the **Power Query Shared Library** — a collection of reusable Power Query (M) functions for Power BI and Excel.

## Getting Started

Each function is available as a standalone .pq file in the repository. To use a function:

1. Open **Power Query Editor** in Power BI Desktop or Excel.
2. Create a **Blank Query** and paste the contents of the .pq file.
3. Call the function from any other query in your workbook.

> **Repository:** [github.com/cbaragao/PQ-Shared-Library](https://github.com/cbaragao/PQ-Shared-Library)

## Function Categories

| Category | Functions | Description |
|----------|-----------|-------------|
| [DateTime Functions](DateTime-Functions) | 2 | Date and time manipulation |
| [Geo Functions](Geo-Functions) | 2 | Geographic distance and bearing calculations |
| [Math Functions](Math-Functions) | 6 | Statistics, probability, and math |
| [R Functions](R-Functions) | 2 | R-integrated regression and prediction |
| [SQL Functions](SQL-Functions) | 1 | Native SQL query execution |
| [String Functions](String-Functions) | 8 | Text manipulation and encoding |
| [Table Functions](Table-Functions) | 7 | Table transformation, comparison, and enrichment |
| [Utility Functions](Utility-Functions) | 4 | Control flow, batching, and metadata |
| [UX Functions](UX-Functions) | 10 | Color analysis and accessibility testing |

## All Functions

| Function | Category | Description |
|----------|----------|-------------|
| [AddRandomNumber](AddRandomNumber) | Table | Adds a reproducible Random column to a table. |
| [CalculateEWMA](CalculateEWMA) | Math | Computes Exponential Weighted Moving Average at a specified index. |
| [ConvertColumnToList](ConvertColumnToList) | Table | Converts a table column into a list of text values. |
| [ConvertDateTimeZoneToDate](ConvertDateTimeZoneToDate) | Table | Converts datetime/datetimezone columns to date type. |
| [ConvertListToText](ConvertListToText) | String | Joins non-null list values into a text string. |
| [ConvertToEncodedText](ConvertToEncodedText) | String | Encodes each character as its 3-digit ASCII number. |
| [ConvertToMaskedText](ConvertToMaskedText) | String | Masks characters strictly between two boundary positions in a string. |
| [ConvertToRoundedDateTime](ConvertToRoundedDateTime) | DateTime | Rounds a datetime to the nearest minute interval. |
| [GetColorHue](GetColorHue) | UX | Calculates the hue (0–360°) of a hex color. |
| [GetColorScheme](GetColorScheme) | UX | Retrieves a color scheme from The Color API. |
| [GetCompColor](GetCompColor) | UX | Calculates the complementary color for a hex code. |
| [GetConfidenceInterval](GetConfidenceInterval) | Math | Calculates confidence interval range from z-score and standard deviation. |
| [GetDataQualityMetrics](GetDataQualityMetrics) | Table | Calculates column-level data quality metrics including Null %, Distinct %, Blank %, Error %, and Quality score. |
| [GetErlangC](GetErlangC) | Math | Calculates call center agent requirements using Erlang C. |
| [GetFactors](GetFactors) | Math | Returns all factors of a given number as a sorted list. |
| [GetFileText](GetFileText) | String | Reads a file and returns its content as a text string. |
| [GetFunctionMetadata](GetFunctionMetadata) | Utility | Retrieves name or description metadata for a Power Query function. |
| [GetHexValue](GetHexValue) | UX | Converts RGB values (0–255) to a hex color code. |
| [GetKeyCandidates](GetKeyCandidates) | Table | Analyzes table columns for uniqueness and classifies single and composite key candidates. |
| [GetLinearModelCoefficients](GetLinearModelCoefficients) | R | Performs GLM regression in R and returns coefficient statistics. |
| [GetLuminosity](GetLuminosity) | UX | Calculates the HSL lightness of a hex color. |
| [GetMedianAspectRatio](GetMedianAspectRatio) | UX | Computes median slope and aspect ratio between two series. |
| [GetRGBValue](GetRGBValue) | UX | Converts a hex color code to comma-separated RGB values. |
| [InvokeLogitPrediction](InvokeLogitPrediction) | R | Fits logistic regression in R and appends predictions to the table. |
| [InvokeSQLQuery](InvokeSQLQuery) | SQL | Executes a native SQL query against a data source connection. |
| [MeasureBearing](MeasureBearing) | Geo | Calculates compass direction between two geographic coordinates. |
| [MeasureDistance](MeasureDistance) | Geo | Calculates distance between coordinates using the Haversine formula. |
| [NewBatches](NewBatches) | Utility | Generates a table of batch ranges for chunking operations. |
| [NewRandomNumbers](NewRandomNumbers) | Math | Generates a sorted list of distinct reproducible random integers. |
| [RemoveChars](RemoveChars) | String | Removes unwanted characters from text based on configurable options. |
| [RemoveHTMLTags](RemoveHTMLTags) | String | Strips HTML tags and returns plain text content. |
| [GetSchemaComparison](GetSchemaComparison) | Table | Compares the column schemas of two tables. |
| [SelectCase](SelectCase) | Utility | Evaluates predicates and returns the matching result (switch/case). |
| [SelectDynamicList](SelectDynamicList) | Utility | Selects items from a list using individual values or range notation. |
| [SplitAndValidate](SplitAndValidate) | String | Splits text and validates each segment against named pattern rules. |
| [SplitByCharacterType](SplitByCharacterType) | String | Tokenizes text into runs of Alpha, Numeric, and Special characters. |
| [TestBenford](TestBenford) | Math | Tests whether a number follows Benford's Law. |
| [TestColorBlindness](TestColorBlindness) | UX | Simulates how a color appears under different color blindness types. |
| [TestColorContrast](TestColorContrast) | UX | Tests if two colors meet the WCAG AA contrast ratio standard. |
| [TestWebAimContrast](TestWebAimContrast) | UX | Tests color contrast via the WebAIM API against all WCAG 2.0 levels. |
| [UpdateColumnNames](UpdateColumnNames) | Table | Replaces text in column names and applies proper case formatting. |
