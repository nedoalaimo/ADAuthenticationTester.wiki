# Active Directory Authentication Tester

The Active Directory Authentication Tester is a .NET Core console application that demonstrates how to authenticate a user against an Active Directory domain or a local machine and retrieve the user's authorization groups. The application is designed to be a simple example of how to perform these operations using the System.DirectoryServices.AccountManagement namespace.

## Getting Started
To use the Active Directory Authentication Tester, you will need to have the .NET Core SDK installed on your machine. You can download the SDK from the [.NET Core website](https://dotnet.microsoft.com/download). Once you have installed the SDK, you can clone the repository and build the application using the following commands:

```bash
git clone https://github.com/nedoalaimo/ActiveDirectoryAuthenticationTester.git

cd ActiveDirectoryAuthenticationTester

dotnet build
```

You can then run the application using the following command:

```bash
dotnet run
```
## Usage
When you run the Active Directory Authentication Tester, you will be prompted to enter your username and password. You can enter your Active Directory domain credentials to authenticate against the domain, or your local machine credentials to authenticate against the local machine.

If authentication is successful, the application will retrieve and print the authorization groups for the authenticated user. If authentication fails, the application will print an error message.

## Contributing
If you would like to contribute to the Active Directory Authentication Tester, please fork the repository and create a pull request with your changes. Before submitting a pull request, please ensure that your changes are thoroughly tested and documented.

## License
The Active Directory Authentication Tester is licensed under the MIT License. See the [LICENSE](https://github.com/username/ActiveDirectoryAuthenticationTester/blob/main/LICENSE) file for more information.