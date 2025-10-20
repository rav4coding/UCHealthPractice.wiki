

# 1. High level diagrams

## 1.1 Solution/projects structure

<img width="367" height="706" alt="image" src="https://github.com/user-attachments/assets/05d962b0-8280-4d68-a4f0-730a23871c62" />

* UCHealthWebApp is a ASP.NET MVC Web application. 
* UCHealthWebAPI is a ASP.NET Core API application.
* UCHealthModel is DataContract object models.

## 1.2 Flows

<img width="1391" height="661" alt="image" src="https://github.com/user-attachments/assets/98e17350-8040-4a9c-8f84-2d8be5a16f35" />



# 2. Data Model Separation

<img width="1002" height="273" alt="image" src="https://github.com/user-attachments/assets/a2185654-f9d0-462b-99d4-18ee34acc6b0" />

Core Principle: Decoupled Data Models
The solution utilizes a layered architecture where each component maintains distinct data models, ensuring independence and separation of concerns. All projects must remain fully decoupled regarding their internal data structures.

| Projects| Model Type | Responsibility |
| :--- | :--- | :--- |
| UCHealthWebAPI | Entity Models | Define the schema for database interaction (CRUD operations). | Database Integration. These models represent the exact structure of the data as stored in the persistent layer.
| UCHealthModel| Data Contract (DTO) | Facilitate communication and data transfer between the WebAPI and WebApp. |Inter-Layer Communication. These models are the public-facing contract and prevent internal API changes from breaking the WebApp
| UCHealthWebApp | View Models | Structure data specifically for display and interaction within the User Interface (UI). |UI Binding. These models handle UI state, validation, and presentation logic.

## 2.1 Use AutoMapper to convert data between models.
1. Nuget package: **AutoMapper**

2. Implement the PatientProfile

```csharp

using AutoMapper;

public class PatientProfile : Profile
{
        public PatientProfile()
        {

            CreateMap<PatientDto, PatientListViewModel>()
                // Custom mapping for Ignore some properties
                //.ForMember(dest => dest.FootprintInformation, opts => opts.Ignore())

                // Custom mapping for 'FullName'
                //.ForMember(dest => dest.Name, opt => opt.MapFrom(src => src.FirstName + " " + src.LastName))

                // Custom mapping for 'Age' (a calculation)
                //.ForMember(dest => dest.Age, opt => opt.MapFrom(src => DateTime.Today.Year - src.DateOfBirth.Year))

                // Custom mapping for complex rules
                .AfterMap(AfterMapToPatientViewModel);

            CreateMap<PatientDto, PatientDetailsViewModel>();
            // If the property names are the same or no calculation/logic, it doesn't require any extra config here

        }

        private void AfterMapToPatientViewModel(PatientDto src, PatientListViewModel des)
        {
            if (src == null || des == null) throw new ArgumentException();
            // complex calculation/logic/different property name..


        }
}

```
 
3. Do mapping/converting data

```csharp

    public class PatientApiService: IPatientApiService
    {
        private readonly HttpClient _httpClient;
        private readonly IMapper _mapper;
        public PatientApiService(IMapper mapper, HttpClient httpClient)
        {
            _httpClient = httpClient;
            _mapper = mapper;
        }

        public async Task<IEnumerable<PatientListViewModel>> GetPatientsAsync()
        {
            // 1. Call API and deserialize directly into the shared DTO
            var dtos = await _httpClient.GetFromJsonAsync<IEnumerable<PatientDto>>("api/Patients");

            // 2. Map DTOs to UI-specific View Models
            var output = dtos?.Select(d => _mapper.Map<PatientListViewModel>(d));

            return output ?? Enumerable.Empty<PatientListViewModel>();
        }

        public async Task<PatientDetailsViewModel> GetPatientDetailsAsync(int id)
        {
            // 1. Call API and deserialize directly into the shared DTO
            var dto = await _httpClient.GetFromJsonAsync<PatientDto>($"api/Patients/{id}");

            if (dto == null)
                throw new Exception($"Patient not found( id = '{id}').");

            // 2. Map DTO to UI-specific View Model
            return _mapper.Map<PatientDetailsViewModel>(dto);
        }
    }

```
4. Declare in Program.cs for application that uses Dependency Injection
`builder.Services.AddAutoMapper(cfg => { }, typeof(PatientProfile));`

# 3. Unit tests
# 4. Deployment notes

