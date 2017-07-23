# Installation Windows: 


1. Install Java3D option, Today it is java3d-1_5_1-windows-amd64.exe or java3d-1_5_1-windows-i586.exe
  You may have to install Java3D package for amd64 or i586 depending on which Java you have in your computer.
  It is safe to install both. You can check version and architecture of java by running `java -version' from command prompt. If it shows 64-bit it is amd64. Otherwise it is 32-bit.

2. Install Advanced Imaging option from Oracle Java 8 SE downloads. Currently http://www.oracle.com/technetwork/java/javasebusiness/downloads/java-archive-downloads-java-client-419417.html#7380-JAI-1.1.1_01-oth-JPR

3. Download last release of Fanera from [https://github.com/markmal/fanera/releases](https://github.com/markmal/fanera/releases)

4. Create on your computer a folder named "Fanera", unzip the fanera zip into there. 

5. Run **fanera.jar** from File Explorer.
  ! Caveat - Java i586 may fail to show preview with error : java.lang.OutOfMemoryError: Java heap space.
 If it happens you have to call it from command line with Xmx parameter, like that :
 * Solution 1: run `fanera.cmd`
 * Solution 2: run in command window: `java -Xmx1024m -jar fanera.jar`
 * Solution 3: set Windows System Environment variable  `_JAVA_OPTIONS` by setting/adding `-Xmx1024m` to it
