All standards on this page should be followed by all developers!

# String comparison
When doing string comparison, use [string.equals](http://msdn.microsoft.com/en-us/library/c64xh8f9(v=vs.110).aspx) _always_. For the StringComparison argument, please use _InvariantCultureIgnoreCase_. This ensures that string comparison will be completely agnostic (case and otherwise), meaning fewer bugs will crop up.