## Deployment Information

### Deployment Platform
This project is deployed using the following:

- Platform: SmarterASP
- Environment: .NET

### 🔗 Website URL
Access the application at: http://annqk569-001-site1.qtempurl.com

---

## ⚠️ Notes
- These accounts are for **testing and demonstration purposes only**.
- Please do not change passwords or modify critical data when reviewing the system.

---

## 🔑 Login Information

This popup below will exist when you enter this website. To explore the features, you can use the following login.

<img width="556" height="314" alt="image" src="https://github.com/user-attachments/assets/5e34ca36-63ed-4b86-a117-6e38b59be362" />

### Default Login Account
- **Username:** 11297428
- **Password:** 60-dayfreetrial

---

## 👥 Test Accounts by Role

| Role | Username / Email | Password |
|-----|------------------|---------|
| Admin | admin@example.com | ad123456 |
| Manager | patient1@example.com | pa123456 |
| Staff | professional5@example.com | pro123456 |

---

## 🛠️ Note for developer
There is some notice for you - a developer.
- SQL init file: [SQL init file](./FindingHealthcareSystem.sql)

ASP.NET Core MVC dependencies have been added to the project.
(These dependencies include packages required to enable scaffolding)

However you may still need to do make changes to your project.

1. Suggested changes to Startup class:

    1.1 Add a constructor:
        public IConfiguration Configuration { get; }

        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
        }

    1.2 Add MVC services:
        public void ConfigureServices(IServiceCollection services)
        {
            // Add framework services.
            services.AddMvc();
        }

    1.3 Configure web app to use MVC routing:

        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }
            else
            {
                app.UseExceptionHandler("/Home/Error");
            }

            app.UseStaticFiles();

            app.UseMvc(routes =>
            {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }

2. Replace the project name and namespace in the newly scaffolded files:

    2.1 The file _Layout.cshtml contains the string "AppName" in a few places. It can be globally replaced with the name of the app.

    2.2 The file _ViewImports.cshtml contains the string "Root_Namespace". It should be replaced with the root namespace of the project.

