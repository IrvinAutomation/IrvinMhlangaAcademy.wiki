 public void LogException(Exception ex)
 {
     string todayDate = DateTime.Now.ToString("yyyyMMdd");
     var logDirectory = Path.Combine($"C:\\TestResults_{todayDate}\\PDO_Logs_{todayDate}");
     var logFilePath = Path.Combine(logDirectory, "PDO_Logs.txt");

     if (!Directory.Exists(logDirectory))
     {
         Directory.CreateDirectory(logDirectory);
     }

     // Retrieve test details
     string testClassName = TestContext.CurrentContext.Test.ClassName; // Gets the class name
     string testMethodName = TestContext.CurrentContext.Test.MethodName; // Gets the test method name

     // Capture stack trace to get the failing line number
     var stackTrace = new System.Diagnostics.StackTrace(ex, true);
     var frame = stackTrace.GetFrame(stackTrace.FrameCount - 1); // Get the last frame where the error occurred
     int lineNumber = frame?.GetFileLineNumber() ?? -1;

     string logContent = Environment.NewLine + "----------------------------------------------------"
         + Environment.NewLine + $"ERROR: {DateTime.Now}"
         + Environment.NewLine + "----------------------------------------------------"
         + Environment.NewLine + $"Test Class: {testClassName}"
         + Environment.NewLine + $"Test Name: {testMethodName}"
         + Environment.NewLine + $"Line Number: {lineNumber}"
         + Environment.NewLine + $"Exception: {ex.Message}"
         + Environment.NewLine + $"StackTrace: {ex.StackTrace}";

     File.AppendAllText(logFilePath, logContent);
     Console.WriteLine($"Log file updated at: {logFilePath}");
 }

//On the try and catch Test class, you can call up this like
   catch (Exception ex)
   {
       _setUp.LogException(ex);
       throw;
   }