
java.lang.StackOverflowError while using a RegEx to Parse big strings

If you really need to use a regex that overflows your stack, you can increase the size of your stack by passing something like -Xss40m to the JVM.