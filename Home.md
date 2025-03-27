public class SampleSizeCalculator
{
    /// <summary>
    /// Calculates the required sample size based on statistical parameters
    /// </summary>
    /// <param name="confidenceLevel">Confidence level (90, 95, or 99)</param>
    /// <param name="marginOfError">Margin of error (1-20)</param>
    /// <param name="populationProportion">Population proportion (0-100)</param>
    /// <param name="isFinitePopulation">True if population is finite</param>
    /// <param name="populationSize">Population size (required if finite population)</param>
    /// <returns>Required sample size rounded up to next integer</returns>
    /// <exception cref="ArgumentException">Thrown when input parameters are invalid</exception>
    public static double CalculateSampleSize(double confidenceLevel, 
                                            double marginOfError, 
                                            double populationProportion, 
                                            bool isFinitePopulation, 
                                            double populationSize)
    {
        // Validate inputs
        if (confidenceLevel != 90 && confidenceLevel != 95 && confidenceLevel != 99)
            throw new ArgumentException("Confidence level must be 90, 95, or 99");

        if (marginOfError < 1 || marginOfError > 20)
            throw new ArgumentException("Margin of error must be between 1 and 20");

        if (populationProportion < 0 || populationProportion > 100)
            throw new ArgumentException("Population proportion must be between 0 and 100");

        if (isFinitePopulation && populationSize <= 0)
            throw new ArgumentException("Population size must be greater than 0 when finite population is selected");

        // Convert percentages to decimals
        marginOfError /= 100;
        populationProportion /= 100;

        // Get z-score based on confidence level
        double zScore = confidenceLevel switch
        {
            90 => 1.645,
            95 => 1.96,
            99 => 2.576,
            _ => throw new ArgumentException("Invalid confidence level")
        };

        // Calculate initial sample size (infinite population)
        double p = populationProportion;
        double q = 1 - p;
        double numerator = Math.Pow(zScore, 2) * p * q;
        double denominator = Math.Pow(marginOfError, 2);
        double sampleSize = numerator / denominator;

        // Adjust for finite population if applicable
        if (isFinitePopulation)
        {
            sampleSize = (sampleSize * populationSize) / 
                        (sampleSize + populationSize - 1);
        }

        // Return rounded up value
        return Math.Ceiling(sampleSize);
    }
}

// Example usage in a console app:
class Program
{
    static void Main(string[] args)
    {
        try
        {
            double sampleSize = SampleSizeCalculator.CalculateSampleSize(
                confidenceLevel: 95,
                marginOfError: 5,
                populationProportion: 50,
                isFinitePopulation: false,
                populationSize: 0  // Ignored when isFinitePopulation is false
            );

            Console.WriteLine($"Required Sample Size: {sampleSize}");
        }
        catch (ArgumentException ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
        }
    }
}