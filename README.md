# PyYAML Usage

**PyYAML** is the standard library for working with **YAML** in **Python**, making it easy to convert YAML data into native Python data structures like dictionaries and lists. This allows you to effortlessly read, write, and manipulate configuration files. For those unfamiliar with the YAML format, an introduction to [YAML syntax](https://github.com/srimarrivada/YAML-Syntax/blob/main/README.md) is recommended before diving in.

**PyYAML** (`pyyaml`) is most widely used YAML library for Python due to its simplicity and support for all Python 2 and Python 3 releases. It is primarily built on **YAML 1.1** specification and allows Python developers to easily read and write YAML files from simple configuration settings to complex data structures. For projects that require parsing **YAML 1.2** specifications or need to preserve the original comments and formatting, `ruamel.yaml` library is recommended instead. This alternative library is built on PyYAML but adds a special "round-trip" feature, preserving the YAML file's original formatting, comments, and style during the load, modify, and save process.

This document primarily focuses on using `pyyaml` library to parse YAML data in Python.

### Verify Python in Windows
PyYAML requires a working installation of Python on any operating system such as Windows, Linux or MacOS. For the latest versions of PyYAML such as **PyYAML 6.0** and later, **Python 3.5** or higher version is required.

If Python software is not already installed in your system, you can install the standalone Python from [Python Downloads](https://www.python.org/downloads/) website. As an alternative, it is recommended to install [Anaconda Distribution](https://www.anaconda.com/docs/main) which is an open source platform that comes pre-packaged with a vast collection of commonly used libraries built for Python and R programming languages that are heavily used in Data Science, Data Engineer and Data Analytics fields. Refer to [Official Anaconda Installation Guide](https://www.anaconda.com/docs/main) on how to install it. 

Once Python or Anaconda is installed, configure the `PATH` environment variable defining the standalone Python installation path or Anaconda installation path.

To verify the **standalone version of Python** installed in Windows, open a new **Command Prompt** or **Windows PowerShell** application and run the following command:
```
python --version
```

To verify the **Python version installed with Anaconda distribution** in Windows, open a new **Anaconda Prompt** application and run the following command:
```
python --version
```

If **Anaconda** distribution is installed, it allows to verify many preinstalled Python IDEs (Integrated Development Environments) such as **Jupyter Notebook**, **JupyterLab**, **Spyder** etc. _(a Python IDE is recommended to execute Python code and see results line by line)_.

For example, check the **Jupyter Notebook** installation using either of the below ways:
* Open the **Anaconda Prompt** application and run the following command:
  ```
  pip show notebook
  ```
* Open the **Anaconda Navigator** application to see a list of various Python IDEs including **Jupyter Notebook** installed which can be launched directly from the Anaconda Navigator.

### Setup Virtual Environment
Before installing Python libraries, it is a best practice to create a project specific folder and setup a virtual environment to isolate dependencies from the existing Python environment, preventing conflicts with other Python projects.

To create a virtual environment using Anaconda (which I am using), open **Anaconda Prompt** and run the following commands to create and activate the virtual environment named `pyyaml_venv`.
```
conda create -n pyyaml_venv -y
conda activate pyyaml_venv
```

Once the virtual environment is activated, it displays `(pyyaml_venv)` before the prompt.

To create a virtual environment using standalone Python, create a new folder and open a **Command Prompt** and run the following commands to create and activate the virtual environment named `pyayml_venv`.
```
cd <new_folder_path>
python -m venv pyyaml_venv
pyyaml_venv\Scripts\activate
```
Once the virtual environment is activated, it displays `(pyaml_venv)` before the prompt.

### Install PyYAML Library
In the virtual environment created using Anaconda, install the `pyyaml` library using either of the following commands:
```
conda install pyyaml
```
or _(use this command to install in standalone Python)_
```
pip install pyyaml
```

### Install Interactive Python IDE
Though this is not mandatory, it is good to use any interactive Python Integrated Development Environment (IDE) such as **Jupyter Notebook**, **Spyder**, etc. to easily write and execute Python code line by line, receiving immediate output on the console.

Anaconda distribution by default comes with **Jupyter Notebook** and **JupyterLab** IDEs which are widely used for interactive Python code execution but in a Python virtual environment created using Anaconda (or using standalone Python), Jupyter Notebook needs to be installed manually in the virtual environment.

In the Anaconda virtual environment, run either of the following commands to install **Jupyter Notebook** and **IPython Kernel** (which is needed for Jupyter):
```
conda install jupyter ipykernel
```
or _(use this command to install in standalone Python)_
```
pip install notebook ipykernel
```

Now, run the following command to start **Jupyter Notebook** which by default launches from the current directory (`C:\users\<username>`):
```
jupyter notebook
```

In few seconds, it opens the **Jupyter** application in a web browser, displaying all files and folders available in the current directory.

**<ins>Note:</ins>** To launch **Jupyter Notebook** from a different directory, navigate to the desired directory _(for example, `D:\Learning\Python\Projects`)_ first and start **Jupyter Notebook** in the Anaconda virtual environment using below commands:

```
cd <desired_directory>
jupyter notebook
```

In the **Jupyter** web application, navigate to the desired directory and click on **New** dropdown and select **Python 3 (pykernel)**. It then creates a file named `Untitled.ipyb` in the directory and opens up that file to execute Python code.

### Verify PyYAML Version
In any Python interpreter such as **Jupyter Notebook** IDE, run the following Python code to import **PyYAML** library (`yaml` module) and check its version _(use **Shift + Enter** keys or **Run** button to execute code in Jupyter)_. 
```
import yaml
print(yaml.__version__)
```

If **Jupyter Notebook** is not available, the above code can be executed by launching the standalone Python interpreter by running `python` command in **Command Prompt**.

PyYAML often comes with a complied C binding for the **LibYAML** library to make PyYAML run much faster.  
Run the following code to verify if LibYAML library is bundled with the PyYAML library _(this code returns `True` if LibYAML has been bundled with the installed PyYAML)_.
```
print(yaml.__with_libyaml__)
```

### Read YAML Document
PyYAML provides various loader classes for parsing YAML content into Python objects, each loader class offering different levels of security and feature support.

There are four primary loader classes in PyYAML:
* `BaseLoader` is the most basic loader which loads the fundamental YAML structures, treating all scalars (like integers, booleans) as strings only and constructs only basic Python objects (`str`, `list`, `dict`), offering the highest level of safety with limited functionality.
* `SafeLoader` loads a safe subset of the YAML document, preventing the execution of arbitrary code embedded within a YAML document. It is useful while loading YAML from untrusted sources since it supports only standard YAML data types (strings, integers, booleans, maps, sequences) and does not construct Python class instances, avoiding potential security risks. For convenience, PyYAML provides `yaml.safe_load()` function that internally utilizes `Loader` class with the `SafeLoader` class to load trusted YAML data.
* `FullLoader` loads the complete YAML document supporting all standard, library, custom tags and complex data types but avoids arbitrary code execution, making it safer than `UnsafeLoader` but less restrictive than `SafeLoader`. This is recommended for trusted YAML data that requires advanced features. For convenience, PyYAML provides `yaml.full_load()` function that internally utilizes `FullLoader` class.
* `UnsafeLoader` (or `Loader` for backwards compatibility) is the less secure loader which loads the complete YAML document and can potentially execute arbitrary code that defines custom Python objects or types. This is not recommended due to security concerns when dealing with external or untrusted YAML files. For convenience, PyYAML provides `yaml.unsafe_load()` function that internally utilizes `UnsafeLoader` class.

These loader classes can be specified to `yaml.load(Loader=FullLoader)` function which by default utilizes `FullLoader` class.

The recommended way of reading a YAML document is by calling `safe_load(stream)` function to safely loads YAML data from a stream (file or string) into Python objects. 

### Load Document From Stream
The PyYAML load functions such as `load()`, `safe_load()`, `full_load()` and `unsafe_load()` accept a single argument, which is a universal stream of strings or bytes or file objects.

To read YAML content from a string, run the following code in **Jupiter Notebook** or **Python** interpreter:
```
import yaml
yaml_data = """
name: Jane Dew
age: 30
city: New York
hobbies:
  - reading
  - hiking
"""
data=yaml.safe_load(yaml_data)
print(data)
```

When the above code is executed, PyYAML parses the string and deserializes data to a Python dictionary object and displays below output:
```
{'name': 'Jane Dew', 'age': 30, 'city': 'New York', 'hobbies': ['reading', 'hiking']}
```

The below example safely loads YAML data from a byte string:
```
import yaml
yaml.safe_load(b"name: \xce\x99\xcf\x89\xce\xac\xce\xbd\xce\xbd\xce\xb7\xcf\x82")
```

When the above code is executed, PyYAML parses the byte string and detects the UTF-8 encoding and decodes the byte string into a Unicode string, displaying the below output:
```
{'name': 'Ιωάννης'}
```

Note that YAML 1.2 specification supports Unicode encoded with UTF-8, UTF-16, or UTF-32 for compatibility with JSON, but because the PyYAML library builds on YAML 1.1 specification, it supports only UTF-8 and UTF-16 encoding.

For example:
```
import yaml
yaml.safe_load("name: Ιωάννης".encode("utf-8"))
yaml.safe_load("name: Ιωάννης".encode("utf-16"))
yaml.safe_load("name: Ιωάννης".encode("utf-32"))
```

When the above code is executed, it safely loads the string encoded with UTF-8 and UTF-16 but throws error when it tries to load with UTF-32 encoding.

To read a YAML file through PyYAML, create a file named `person.yaml` in the current directory with the below contents in the file:
```
name: John Doe
age: 30
contact:
  email: jane.doe@example.com
  phone:
    type: home
    details:
      country_code: +1
      area_code: 123
      number: +1-123-456-7890
```

Run the following code to load `person.yaml` file available in the current directory:
```
import yaml
with open ('person.yaml','r') as file:
    data=yaml.safe_load(file)

print(data)
type(data)
```

When the above code is executed, PyYAML parses the file and deserializes data to a Python dictionary object and displays below output:
```
{'name': 'John Doe', 'age': 30, 'contact': {'email': 'jane.doe@example.com', 'phone': {'type': 'home', 'details': {'country_code': 1, 'area_code': 123, 'number': '+1-123-456-7890'}}}}
```

### Load Multiple Documents
PyYAML provides `load_all()`, `safe_load_all()`, `full_load_all()`, and `unsafe_load_all()` functions to load multiple YAML documents in a single YAML file or string and converts into a Python generator object. These functions must be used depending on the need but `safe_load_all()` is the most recommended way which avoids any arbitrary code execution while loading multiple YAML documents from untrusted sources.

Run the following code to load multiple YAML documents stored in a YAML formatted string:
```
import yaml
multi_yaml_string = """
---
# Document 1: Full-Time Employee
worker_type: employee
id: 101
name: Jane Doe
contact:
  email: jane.doe@example.com
  phone: 1-234-5678
department: Engineering
job_title: Senior Software Engineer
salary: 120000
hire_date: 2025-05-10
---
# Document 2: Contractor
worker_type: contractor
id: 201
name: John Smith
contact:
  email: john.smith@contractor.net
  phone: 1-123-9999
project: Mobile App Development
contract_start: 2025-08-01
contract_end: 2025-12-31
billing_rate: 150 # per hour
..."""

docs=yaml.safe_load_all(multi_yaml_string)

for doc in docs:
    print(doc)
```

When the above code is executed, PyYAML parses the string and deserializes data to a Python generator object and displays below output:
```
{'worker_type': 'employee', 'id': 101, 'name': 'Jane Doe', 'contact': {'email': 'jane.doe@example.com', 'phone': '1-234-5678'}, 'department': 'Engineering', 'job_title': 'Senior Software Engineer', 'salary': 120000, 'hire_date': datetime.date(2025, 5, 10)}
{'worker_type': 'contractor', 'id': 201, 'name': 'John Smith', 'contact': {'email': 'john.smith@contractor.net', 'phone': '1-123-9999'}, 'project': 'Mobile App Development', 'contract_start': datetime.date(2025, 8, 1), 'contract_end': datetime.date(2025, 12, 31), 'billing_rate': 150}
```

### Write YAML Document
PyYAML provides various dumper classes for parsing Python objects into YAML, each dumper class offering different levels of security and feature support.

There are two primary dumper classes in PyYAML:
* `Dumper` is the base dumper class which serializes a Python object into a YAML stream, including all standard, custom tags and Python-specific tags for custom classes and arbitrary objects. It is helpful when the complete object information needs to be preserved so it can be loaded back into identical Python objects but it is not recommended to use since it can expose to security vulnerabilities causing potential risks. For convivence, PyYAML provides `yaml.dump()` function that internally utilizes `Dumper` class by default.
* `SafeDumper` is a safer alternative to the default Dumper since it restricts the types of Python objects that can be serialized, preventing the dumping of arbitrary Python objects that could potentially lead to security vulnerabilities during deserialization. This is generally recommended unless there is a need to dump custom Python class instances. For convenience, PyYAML provides `yaml.safe_dump()` function that internally utilizes `SafeDumper` class.

These dumper classes can be specified to `yaml.dump(Dumper=Dumper)` function which by default utilizes `Dumper` class.

### Dump Document Into Stream
The PyYAML dump functions such as `dump()` and `safe_dump()` accept a primary argument with a dictionary type data.

To dump into a YAML formatted document, run the following code:
```
import yaml
dictionary = {"name": "Jane Dew", "age": 30, "city": "New York", "hobbies": ["reading", "hiking"]}
doc=yaml.safe_dump(dictionary)
print(doc)
type(doc)
```

When the above code is executed, PyYAML parses the dictionary object and serializes data to a YAML formatted string and displays below output:
```
age: 30
city: New York
hobbies:
- reading
- hiking
name: Jane Dew
```

The PyYAML dump functions `dump()` and `safe_dump()` accept a secondary argument to specify the target stream which could be an IO or a file. 

When an IO stream is specified to the dump functions, they return `None` and data from the stream needs to be extracted as needed.
```
import yaml
import io
dictionary = {"name": "Jane Dew", "age": 30, "city": "New York", "hobbies": ["reading", "hiking"]}
stream = io.StringIO()
print(yaml.safe_dump(dictionary, stream))

print(stream.getvalue())
```

To dump the YAML content into a file, open the file in write mode and dump data as below:
```
import yaml
dictionary = {"name": "John Doe", "age": 30, "city": "New York", "hobbies": ["reading", "hiking"]}

with open ("person_dump.yaml", mode="w") as file:
    print(yaml.safe_dump(dictionary, file))
```
Once the above code is executed, verify if `person_dump.yaml` got created with YAML structure.

### Dump Multiple Documents
PyYAML provides `dump_all()` and `safe_dump_all()` functions to dump YAML content as multiple documents.

Run the following code to dump into multiple YAML documents:
```
import yaml
dict_list = [
    {"worker_type": "employee", "id": 101, "name": "Jane Doe", 
     "contact": {"email": "jane.doe@example.com", "phone": "1-234-5678"}, "department": "Engineering", "salary": 120000
    },
    {"worker_type": "contractor", "id": 201, "name": "John Smith",
     "contact": {"email": "john.smith@contractor.net", "phone": "1-123-9999"}, "project": "Mobile App Development", "billing_rate": 150
    }
]

yaml_data=yaml.safe_dump_all(dict_list)
print(yaml_data)

type(yaml_data)
```

When the above code is executed, PyYAML parses and serializes the list of Python dictionaries to a multi-document YAML stream and displays below output:
```
contact:
  email: jane.doe@example.com
  phone: 1-234-5678
department: Engineering
id: 101
name: Jane Doe
salary: 120000
worker_type: employee
---
billing_rate: 150
contact:
  email: john.smith@contractor.net
  phone: 1-123-9999
id: 201
name: John Smith
project: Mobile App Development
worker_type: contractor
```

### Dump Formatted Documents
All PyYAML dump functions which are `dump()`, `safe_dump()`, `dump_all()` and `safe_dump_all()` accept optional arguments to control the output formatting. These arguments include:
* `default_flow_style` which defines if nested collections (maps and sequences) to be displayed in Flow style or Block style. By default, this is set to `False`.
* `sort_keys` which determines if keys in mapping should be sorted alphabetically. By default, this is set to `True`.
* `indent` which specifies the number of spaces used for indentation in block style. This is an integer value which must be between `1` and `10`. It's default value is `2`.
* `width` which specifies the maximum line width for the output. This value must be bigger than twice the `indent`.
* `explicit_start` which defines if Document Start marker (`---`) to be added to the output. By default, this is set to `False`.
* `explicit_end` which defines if Document End marker (`…`) to be added to the output. By default, this is set to `False`.
* `default_style` which defines the quotation style and accepts either `None` or `"'"` or `'"'` values.
* `allow_unicode` which controls the output when special characters are used. By default, this is set to `False` allowing to escape non-ASCII characters and when set to `True`, it outputs Unicode characters directly without escaping and double-quoting.
* `encoding` which specifies the encoding string (such as `'utf-8'`) to use when writing to a binary stream.
* `canonical` which defines if YAML output to be displayed in the canonical, strictly ordered form. By default, this is set to `False`.
* `line_break` which specifies a newline character and accepts either `'\r'` or `'\n'` or `'\r\n'` values.
* `tags` which accepts a dictionary value defining tag directives that maps custom tag handles to valid URI prefixes recognized by a YAML parser.
* `version` which accepts a tuple value with major and minor YAML version (_such as `(1, 2)` to specify version 1.2)_.

Run the following code to dump data with formatted output:
```
import yaml
person_data = {
    'name': 'John Doe', 
    'age': 30,
    'occupation': 'Software Engineer',
    'skills': ['Python', 'YAML'],
    'address': {
        'office': {
            'street': '101 Avenue',
            'city': 'New York'
        },
        'home': {
            'street': '15 Parkway',
            'city': 'Washington'
        }
    },
    'contact': {
        'email': 'john.doe@example.com', 
        'phone': '1-234-5678'
    }
}

# Dump to a string with block style and unsorted keys
custom_yaml = yaml.dump(person_data, sort_keys=False, default_flow_style=False)
print(custom_yaml)

# Dump to a file with indentation level 4 and double-quoted scalars
with open('custom_person_output.yaml', 'w') as file:
    yaml.dump(person_data, file, indent=4, default_style='"')
```

When the above code is executed, it displays a string output in block style with unsorted keys and creates a file named `custom_person_output.yaml` with 4 spaces indentation and double quoted scalars.

### Create Custom Tags
Creating and using custom tags in PyYAML involves various steps including:
* Defining custom data structure.
* Creating a Python class to represent the custom data structure.
* Implementing a representer for serializing the custom data structure to represent a specific Python object in YAML and a constructor for deserializing custom data structure to construct a YAML custom tag into a Python object.
* Registering the custom tag with PyYAML.

Consider a YAML example to define company information in a hierarchical structure, such as a company with departments, where each department has a manager and employees with their name, age and address. For this example, different custom tags such as `!company`, `!department`, `!person` and `!address` can be used and nested within one another.

Create a YAML file named `company.yaml` with the following contents in the current directory:
```
# YAML file representing the organizational structure of a company
!company # Custom YAML tag identifying a company object
name: Tech Solutions Inc.
departments: 
- !department # Custom YAML tag for a department object
  name: Engineering
  manager:
    !person # Custom YAML tag for a person object
    name: John Doe
    age: 32
    address: !address # Custom YAML tag for an address object
      street: 456 Oak Avenue
      city: New York
      country: USA
  employees: 
  - !person
    name: Alice Johnson
    age: 34
    address: !address
      street: 123 Mountain View
      city: Boulder
      country: USA
  - !person
    name: Bob Smith
    age: 29
    address: !address
      street: 456 Trailhead Lane
      city: Denver
      country: USA
- !department
  name: Marketing
  manager:
    !person
    name: Anya Sharma
    age: 38
    address: !address
      street: 15 Lavender Lane
      city: London
      country: UK
  employees:
  - !person
    name: Dennis Menees 
    age: 28
    address: !address
      street: Kings Square
      city: London
      country: UK
```

_**Note:**_ If needed, the above YAML file can be validated in [YAMLLint online tool](https://www.yamllint.com/) to verify for any syntax issues.

Next, create a Python file named `org_structure.py` and add the below code defining various classes, each representing custom data structure for company, department, person and address (corresponding to each custom tag defined in the above YAML file).
```
class Address:
    def __init__(self, street, city, country):
        self.street = street
        self.city = city
        self.country = country
    def __repr__(self):
        return f"{__class__.__name__}(street={self.street},city={self.city},country={self.country})"

class Person:
    def __init__(self, name, age, address):
        self.name = name
        self.age = age
        self.address = address
    def __repr__(self):
        return f"{__class__.__name__}(name={self.name},age={self.age},address={self.address})"

class Department:
    def __init__(self, name, manager, employees):
        self.name = name
        self.manager = manager
        self.employees = employees
    def __repr__(self):
        return f"{__class__.__name__}(name={self.name},manager={self.manager},employees={self.employees})"

class Company:
    def __init__(self, name, departments):
        self.name = name
        self.departments = departments
    def __repr__(self):
        return f"{__class__.__name__}(name={self.name},departments={self.departments})"
```

Next, implement serialization and deserialization logic for the above custom data types and register the respective custom YAML tags in PyYAML. For this, create a new file named `custom_tags.py` in the current directory and add the following code:
```
import yaml
from org_structure import Address, Person, Department, Company

# Define Constructors to convert from YAML to Python
def address_constructor(loader, node):
    values=loader.construct_mapping(node)
    return Address(values['street'],values['city'],values['country'])

def person_constructor(loader, node):
    values=loader.construct_mapping(node)
    return Person(values['name'],values['age'],values['address'])

def department_constructor(loader, node):
    values=loader.construct_mapping(node)
    return Department(values['name'],values['manager'],values['employees'])

def company_constructor(loader, node):
    values=loader.construct_mapping(node)
    return Company(values['name'],values['departments'])

# Define Representers to convert from Python to YAML
def address_representer(dumper, data):
    return dumper.represent_mapping('!address',{'street': data.street,'city': data.city,'country': data.country})

def person_representer(dumper, data):
    return dumper.represent_mapping('!person',{'name': data.name,'age': data.age,'address': data.address})

def department_representer(dumper, data):
    return dumper.represent_mapping('!department',{'name': data.name,'manager': data.manager,'employees': data.employees})

def company_representer(dumper, data):
    return dumper.represent_mapping('!company',{'name': data.name,'departments': data.departments})

# Register all constructors for YAML custom tags with PyYAML
yaml.SafeLoader.add_constructor('!address',address_constructor)
yaml.SafeLoader.add_constructor('!person',person_constructor)
yaml.SafeLoader.add_constructor('!department',department_constructor)
yaml.SafeLoader.add_constructor('!company',company_constructor)

# Register all representers for Python classes with PyYAML
yaml.SafeDumper.add_representer(Address,address_representer)
yaml.SafeDumper.add_representer(Person,person_representer)
yaml.SafeDumper.add_representer(Department,department_representer)
yaml.SafeDumper.add_representer(Company,company_representer)
```

Note that in the above code, `yaml.SafeLoader` and `yaml.SafeDumper` classes are specified to safely load and dump data with custom data structures using `safe_load()` and `safe_dump()` functions. If these classes are not explicitly specified, YAML by default uses `FullLoader` and `Dumper` classes in which case PyYAML will not be able to serialize/deserialize custom data structures using `safe_load()` and `safe_dump()` functions and can serialize/deserialize using other load and dump functions.

Now, YAML file with company data can be safely loaded with custom data types to Python objects which can be safely dumped back to YAML.

Run the following code in any Python interpreter such as **Jupyter Notebook**:
```
from custom_tags import Address, Person, Department, Company

# Load YAML file and deserialize into Python objects
with open('company.yaml') as file:
    company=yaml.safe_load(file)

print("Loaded Python object from company.yaml:")
print(company)
print("-" * 20)
print(f"Company Name: {company.name}")

for dep in company.departments:
    if dep.name=='Engineering':
        print(f"Engineering Department Manager's Name: {dep.manager.name}") 
    if dep.name=='Marketing':
        print(f"Total employees in Marketing Department: {len(dep.employees)}") 
print("-" * 20)

# Create new Python objects and serialize to YAML
new_employee=Person('Mark Jones', 25, Address('969 Cox Rd', 'North Carolina', 'USA'))
for dep in company.departments:
    if dep.name=='Marketing':
        dep.employees.append(new_employee)
print("Added new Marketing employee")
print("\n--- Updated company data in YAML ---")
yaml_data=yaml.safe_dump(company, sort_keys=False)
print(yaml_data)
```

When the above code is executed, PyYAML parses `company.yaml` file and serializes data to a Python object with custom data structure which is displayed along with the company name and other specific data. It then instantiates the `Person` object with new employee data and adds to the existing company names and displays the updated output as below:
```
Loaded Python object from company.yaml:
Company(name=Tech Solutions Inc.,departments=[Department(name=Engineering,manager=Person(name=John Doe,age=32,address=Address(street=456 Oak Avenue,city=New York,country=USA)),employees=[Person(name=Alice Johnson,age=34,address=Address(street=123 Mountain View,city=Boulder,country=USA)), Person(name=Bob Smith,age=29,address=Address(street=456 Trailhead Lane,city=Denver,country=USA))]), Department(name=Marketing,manager=Person(name=Anya Sharma,age=38,address=Address(street=15 Lavender Lane,city=London,country=UK)),employees=[Person(name=Dennis Menees,age=28,address=Address(street=Kings Square,city=London,country=UK))])])
--------------------
Company Name: Tech Solutions Inc.
Engineering Department Manager's Name: John Doe
Total employees in Marketing Department: 1
--------------------
Added new Marketing employee

--- Updated company data in YAML ---
!company
name: Tech Solutions Inc.
departments:
- !department
  name: Engineering
  manager: !person
    name: John Doe
    age: 32
    address: !address
      street: 456 Oak Avenue
      city: New York
      country: USA
  employees:
  - !person
    name: Alice Johnson
    age: 34
    address: !address
      street: 123 Mountain View
      city: Boulder
      country: USA
  - !person
    name: Bob Smith
    age: 29
    address: !address
      street: 456 Trailhead Lane
      city: Denver
      country: USA
- !department
  name: Marketing
  manager: !person
    name: Anya Sharma
    age: 38
    address: !address
      street: 15 Lavender Lane
      city: London
      country: UK
  employees:
  - !person
    name: Dennis Menees
    age: 28
    address: !address
      street: Kings Square
      city: London
      country: UK
  - !person
    name: Mark Jones
    age: 25
    address: !address
      street: 969 Cox Rd
      city: North Carolina
      country: USA
```

PyYAML has a flexibility of defining custom tags directly using `yaml.YAMLObject` sub class without the need of defining and registering constructors and representers explicitly _(using the `yaml.add_constructor()` and `yaml.add_representer()` functions)_. The `yaml.YAMLObject` class uses metaclass magic to register a constructor, which transforms a YAML node to a Python class instance, and a representer, which serializes a Python class instance to a YAML node.

Run the following code to create a `Point` class which calls `yaml.YAMLObject` sub class and represent `x` and `y` values and serialize and deserialize YAML data:
```
import yaml

class Point(yaml.YAMLObject):
    yaml_tag = u"!point"
    def __init__(self, x, y):
        self.x = x
        self.y = y
    def __repr__(self):
        return "%s(x=%s, y=%s)" %(self.__class__.__name__, self.x, self.y)

yaml_string = """
!point
x: 10
y: 20
"""

yaml_load_data=yaml.full_load(yaml_string)
print("---YAML Loaded data---")
print(yaml_load_data)

new_point = Point(35,45)
yaml_dump_data=yaml.dump(new_point)
print("\n---New YAML Dumped data---")
print(yaml_dump_data)
```

Once the above code is executed, it creates a `Point` type with `x` and `y` attributes and registers the custom tag `!point` (specified in `yaml_tag` attribute) with `Point` class that calls `yaml.YAMLObject` subclass which makes easy to deserialize YAML formatted data using `!point` custom tag to the Python custom object `Point` and serializes the Python `Point` object back to YAML structure with `!point` type and displays the following output:
```
---YAML Loaded data---
Point(x=10, y=20)

---New YAML Dumped data---
!point
x: 35
y: 45
```

Note that in the above code, `dump()` and `full_load()` functions are used for YAML data serialization/deserialization to represent custom tags. In this case, if `safe_dump()` or `safe_load()` functions are used, it throws error since these safe functions calls `SafeDumper` and `SafeLoader` classes which by default knows only data represented in scalars (strings, integers, Booleans, nulls, timestamps) and collections (maps and sequences) but not custom tags. However, this default behavior can be overridden by explicitly specifying `yaml_loader` and `yaml_dumper` attributes in the class that calls `YAMLObject` sub class so that safe functions can identify custom tags and serializes/deserializes data safely.

Run the following code to safely convert the point data from YAML to Python and vice versa:
```
import yaml

class Point(yaml.YAMLObject):
    yaml_tag = u"!point"
    yaml_loader = yaml.SafeLoader
    yaml_dumper = yaml.SafeDumper
    def __init__(self, x, y):
        self.x = x
        self.y = y
    def __repr__(self):
        return "%s(x=%s, y=%s)" %(self.__class__.__name__, self.x, self.y)

yaml_string = """
!point
x: 10
y: 20
"""

yaml_load_data=yaml.safe_load(yaml_string)
print("---YAML Loaded data---")
print(yaml_load_data)

new_point = Point(35,45)
yaml_dump_data=yaml.safe_dump(new_point)
print("\n---New YAML Dumped data---")
print(yaml_dump_data)
```

### Use Python Specific Tags
PyYAML uses specific tags to represent various Python-specific data types and objects within a YAML document. These tags allow for the serialization and deserialization of Python objects that do not have direct equivalents in standard YAML types. The YAML file or string using these tags can be parsed using `yaml.load()` or `yaml.unsafe_load()` or `yaml.full_load()` functions to construct Python objects correctly. However, these functions must be used cautiously on untrusted YAML files as these can execute arbitrary Python code.

Some common Python-specific tags in PyYAML include:
* `!!python/bool` to represent a Python `boolean` value (`True` or `False`)
* `!!python/int` to represent a Python `int` object.
* `!!python/long` to represent a Python `long` object (in Python 3).
* `!!python/float` to represent a Python `float` object.
* `!!python/str` to represent a Python `str` object (in Python 3).
* `!!python/bytes` to represent a Python `bytes` object (in Python 3).
* `!!python/Unicode` to represent a Python `unicode` object (in Python 2, equivalent to `str` in Python 3).
* `!!python/datetime` to represent a Python `datetime.datetime` object.
* `!!python/date` to represent a Python `datetime.date` object.
* `!!python/time` to represent a Python `datetime.time` object.
* `!!python/complex` to represent a Python `complex` object.
* `!!python/list` to represent a Python `list` object.
* `!!python/tuple` to represent a Python `tuple` object.
* `!!python/dict` to represent a Python `dict` object.
* `!!python/set` to represent a Python `set` object.

Below are some complex Python-specific tags that can be used to create or call Python objects. These tags are identified as most unsafe and can be parsed using `yaml.unsafe_load()` _(or `yaml.load(Loader=UnsafeLoader)`)_ function only as these execute arbitrary code that can prone to security risks.
* `!!python/name:` is used to represent a specific, named object including a function, class, or variable within a module.
* `!!python/module:` is used to reference and import a specific Python module. Once the module is imported, other tags or commands could then interact with it.
* `!!python/object:` is a general tag used to create an uninitialized object and set its attributes. PyYAML attempts to construct the object by calling the class’s `__new__`  and `__setstate__` methods implicitly.
* `!!python/object/new:` is used to instantiate a specific Python class with arguments by calling the class’s `__new__` method implicitly and `__init__` method explicitly.
* `!!python/object/apply:` is used to call a specific function in a Python module.

To demonstrate these tags, create a YAML file named `python_tags_example.yml` with the below content in the current directory:
```
# Standard scalar tags often load to the expected Python type implicitly,
# but the explicit tags are useful for clarity or specific conversions.
bool_example: !!python/bool yes
int_example: !!python/int 100
float_example: !!python/float 3.14159
str_example: !!python/str This is a string.

# The `long` tag was used in Python 2 for arbitrary-precision integers,
# which are the default integer type in Python 3.
long_example: !!python/long 12345678901234567890

# The `bytes` tag is for binary data, which must be base64-encoded.
bytes_example: !!python/bytes VGhpcyBpcyBiaW5hcnkgZGF0YS4=

# The `unicode` tag is the Python 2 equivalent of the standard `!!str` tag.
# In Python 3, it is equivalent to the normal string type.
unicode_example: !!python/unicode "This is Unicode"

# Date and time tags
#datetime_example: !!python/datetime 2025-08-26 10:30:00
#date_example: !!python/date 2025-08-26
#time_example: !!python/time 10:30:00

# Other built-in data types
complex_example: !!python/complex 2+3j
list_example: !!python/list [1, 2, 3]
tuple_example: !!python/tuple [1, 2, "three", 1+2j]
dict_example: !!python/dict {key1: value1, key2: value2}
#set_example: !!python/set {7, 8, 9}

# Tags for dynamically importing and constructing objects
# Note: These require the specified module/class to exist and be accessible
# during deserialization.
name_example: !!python/name:math.pi
module_example: !!python/module:math

# This requires a class named `Greetings` in a file named `python_example.py`
# that is on the Python path.
object_example: !!python/object:python_example.Greetings
  message: "Hello, world!"
  number: 42

# This requires a `Person` class that takes `name` and `age` as parameters.
# Parameters are passed as simple list (sequence)
object_new_example: !!python/object/new:python_example.Person
  - "Jane Doe"
  - 40

# This requires a `Address` class in `python_example` module, which takes two key words.
# Another example of using !!python/object/new tag with specific key words expected by `Address` class
object_new_example2: !!python/object/new:python_example.Address
  kwds:
    city: New York
    country: USA
  
# This requires a function named `add` in `python_example`, which takes two arguments.
# This tag uses `apply` to call a function during deserialization.
object_apply_example: !!python/object/apply:python_example.add
  args: [100, 200]
```

Then create a Python file named `python_example.py`	_(as the above YAML code expects `pyton_example` module with necessary classes and functions)_ with the below content in the current directory:
```
# Define a Greetings class for storing a message and a number.
class Greetings:
    # It does not require a custom __new__ method for normal instantiation
    def __init__(self, message, number):
        self.message=message
        self.number=number
    def __repr__(self):
        # Provides a user-friendly string representation of the object
        return f"Greetings(message='{self.message}', number={self.number})"

# Define a Person class with a custom __new__ method using positional arguments from YAML.
# The custom __new__ is required to reliably deserialize with unsafe_load().
# This is because PyYAML's unsafe loader often bypasses a normal __init__ call when !!python/object/new tag is used in YAML
class Person:
    def __new__(cls, name, age):
        # Create a new instane of class without calling __init__ yet
        instance = object.__new__(cls)
        # Manually call __init__ with positional values passed from YAML
        instance.__init__(name, age)
        return instance

    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __repr__(self):
        return f"Person(name='{self.name}', age={self.age})"

# Define an Address class with a custom __new__ method using keyword arguments from YAML.
# The custom __new__ is needed to ensure __init__ is called correctly when !!python/object/new tag is used in YAML
class Address:
    def __new__(cls,**kwargs):
        # Create a new instane of class without calling __init__ yet
        instance=super().__new__(cls)        
        # Manually call __init__ with keyword values passed from YAML.
        instance.__init__(**kwargs)
        return instance
    def __init__(self, city, country):
        self.city=city
        self.country=country
    def __repr__(self):
        return f"Address(city='{self.city}', country='{self.country}')"

# Define add function to return sum of two numbers
def add(x,y):
    return x+y

```

Run the following code in any Python interpreter such as **Jupyter Notebook** to parse the YAML file:
```
import yaml
from python_example import Greetings, Person, Address 

with open('python_tags_example.yml', 'r') as file:
    data = yaml.unsafe_load(file)

print("--- Loaded Data ---")
for key, value in data.items():
    print(f"{key}: {value} (type: {type(value)})")
```

Once the above code is executed, it parses the YAML file and displays the loaded data:
```
--- Loaded Data ---
bool_example: True (type: <class 'bool'>)
int_example: 100 (type: <class 'int'>)
float_example: 3.14159 (type: <class 'float'>)
str_example: This is a string. (type: <class 'str'>)
long_example: 12345678901234567890 (type: <class 'int'>)
bytes_example: b'This is binary data.' (type: <class 'bytes'>)
unicode_example: This is Unicode (type: <class 'str'>)
complex_example: (2+3j) (type: <class 'complex'>)
list_example: [1, 2, 3] (type: <class 'list'>)
tuple_example: (1, 2, 'three', '1+2j') (type: <class 'tuple'>)
dict_example: {'key1': 'value1', 'key2': 'value2'} (type: <class 'dict'>)
name_example: 3.141592653589793 (type: <class 'float'>)
module_example: <module 'math' (built-in)> (type: <class 'module'>)
object_example: Greetings(message='Hello, world!', number=42) (type: <class 'python_example.Greetings'>)
object_new_example: Person(name='Jane Doe', age=40) (type: <class 'python_example.Person'>)
object_new_example2: Address(city='New York', country='USA') (type: <class 'python_example.Address'>)
object_apply_example: 300 (type: <class 'int'>)
```

Often, PyYAML may not be able to parse datetime values with Python specific tags using `yaml.full_load()` or `yaml.unsafe_load()` in which case it is recommended to create custom constructors and register tags with `SafeLoader` to load using `safe_load()`.
```
import yaml
#from datetime import datetime

yaml_string = """
datetime_example: !!python/datetime 2025-08-26 10:30:00
date_example: !!python/date 2025-08-26
time_example: !!python/time 10:30:00
set_example: !!python/set {7, 8, 9}
"""

def datetime_constructor(loader, node):
    #return datetime.fromisoformat(loader.construct_scalar(node).strip('Z'))
    return loader.construct_scalar(node)

def date_constructor(loader, node):
    return loader.construct_scalar(node)

def time_constructor(loader, node):
    return loader.construct_scalar(node)

def set_constructor(loader, node):
    return loader.construct_mapping(node)

yaml.SafeLoader.add_constructor('tag:yaml.org,2002:python/datetime', datetime_constructor)
yaml.SafeLoader.add_constructor('tag:yaml.org,2002:python/date', date_constructor)
yaml.SafeLoader.add_constructor('tag:yaml.org,2002:python/time', time_constructor)
yaml.SafeLoader.add_constructor('tag:yaml.org,2002:python/set', set_constructor)

data = yaml.safe_load(yaml_string)

print(data)
```

### Low-Level Functions
PyYAML provides a low-level event-based API with classes and functions for parsing and emitting YAML, similar to SAX for XML. This API allows to get fine-grained control over the YAML serialization process and is typically used for advanced tasks, such as creating custom loaders, adding special tags, handling streaming data, managing complex data manipulation tasks that are not possible with simple YAML load and dump operations. 

Parsing a YAML document (converting YAML to Python objects) is a multi-step process involving several low-level components: 
* **Scanning:** The `yaml.scan()` function takes a stream (a YAML string or file) as input to scan and produces a sequence of tokens such as `StreamStartToken`, `StreamEndToken`, `DocumentStartToken`, `DocumentEndToken`, `KeyToken`, `ValueToken`, etc.  These tokens represent the fundamental components of the YAML document, such as indentation, keys, and values. Each token has a unique meaning and commonly takes `start_mark` and `end_mark` attributes to specify where it starts and where it ends, including the exact line and column number, as well as the offset from the beginning of the document which can be taken as an advantage to manipulate the YAML file.

* **Parsing:** The `yaml.parse()` function takes the sequence of tokens from the scanner _(when a YAML stream is passed to `parse()`, it scans internally to fetch sequence of tokens)_ and produces a sequence of parsing events such as `StreamStartEvent`, `StreamEndEvent`, `DocumentStartEvent`, `DocumentEndEvent`, `AliasEvent`, `ScalarEvent`, etc. These events provide more structured information about the document's hierarchy.

* **Composing:** The `yaml.compose()` function uses the parsing events _(when a YAML stream is passed to `compose()`, it scans and parses internally)_ to build a representation graph with nodes such as `MappingNode`, `SequenceNode` and `ScalarNode`, which is a tree-like data structure that represents the logical structure of the YAML document. This is often the starting point for custom loaders. The `yaml.compose_all()` function uses the parsing events and returns a sequence of representation graphs corresponding to the multiple documents in the stream.

* **Constructing:** The loader classes (`Loader`, `SafeLoader`, `FullLoader` etc.) take the representation graph and construct the final Python objects (dictionaries, lists, strings). 

The process for emitting a YAML document (converting Python objects to YAML) involves the following components: 
* **Serializing:** The `yaml.serialize()` or `yaml.serialize_all()` function takes a representation graph (the logical structure of the Python object) or a sequence of representation graphs and serializes into a stream.

* **Emitting:** The `yaml.emit()` function takes the sequence of parsing events and writes them to a stream, producing the final YAML document.

* **Representing:** The dumper classes (`Dumper`, `SafeDumper`, etc.) represent Python objects as a representation graph before serialization. 

Run the following code to see how these functions work:
```
import yaml

yaml_string = """
name: Alice
age: 30
"""

print(f"---YAML String--- {yaml_string}")

print("\n" + "="*40)
# Step 1: Scan the input stream into tokens
tokens = yaml.scan(yaml_string)
print("---Produced Tokens after scanning YAML---")
for token in tokens:
    print(token)

# Step 2: Parse the tokens into events
events = yaml.parse(yaml_string)
print("\n---Produced Events after parsing---")
for event in events:
    print(event)

# Step 3: Compose the events into a representation graph
node = yaml.compose(yaml_string)
print("\n---Produced Representation graph after composing---")
print(node)

# Step 4: Load into Python objects
loaded_yaml = yaml.safe_load(yaml_string)
print("\n---Produced Python object after loading---")
print(loaded_yaml)

print("\n" + "="*40)
# Serialize a representation graph
print("\n---Produced stream after serializing---")
print(yaml.serialize(yaml.compose(yaml_string)))

# Emit into stream
print("\n---Produced stream after emitting---")
print(yaml.emit(yaml.parse(yaml_string)))

# Direct dump
print("\n---Produced stream after dumping directly---")
print(yaml.dump(yaml.safe_load(yaml_string)))
```

Once the above code is executed, it displays the following output:
```
name: Alice
age: 30

========================================
---Produced Tokens after scanning YAML---
StreamStartToken(encoding=None)
BlockMappingStartToken()
KeyToken()
ScalarToken(plain=True, style=None, value='name')
ValueToken()
ScalarToken(plain=True, style=None, value='Alice')
KeyToken()
ScalarToken(plain=True, style=None, value='age')
ValueToken()
ScalarToken(plain=True, style=None, value='30')
BlockEndToken()
StreamEndToken()

---Produced Events after parsing---
StreamStartEvent()
DocumentStartEvent()
MappingStartEvent(anchor=None, tag=None, implicit=True)
ScalarEvent(anchor=None, tag=None, implicit=(True, False), value='name')
ScalarEvent(anchor=None, tag=None, implicit=(True, False), value='Alice')
ScalarEvent(anchor=None, tag=None, implicit=(True, False), value='age')
ScalarEvent(anchor=None, tag=None, implicit=(True, False), value='30')
MappingEndEvent()
DocumentEndEvent()
StreamEndEvent()

---Produced Representation graph after composing---
MappingNode(tag='tag:yaml.org,2002:map', value=[(ScalarNode(tag='tag:yaml.org,2002:str', value='name'), ScalarNode(tag='tag:yaml.org,2002:str', value='Alice')), (ScalarNode(tag='tag:yaml.org,2002:str', value='age'), ScalarNode(tag='tag:yaml.org,2002:int', value='30'))])

---Produced Python object after loading---
{'name': 'Alice', 'age': 30}

========================================

---Produced stream after serializing---
name: Alice
age: 30


---Produced stream after emitting---
name: Alice
age: 30


---Produced stream after dumping directly---
age: 30
name: Alice
```

In the above code, `yaml.emit()` function took the list of events generated by `yaml.parse()` function. Instead, a list of events can be generated manually corresponding to the Python data and passed to `yaml.emit()` function to display a YAML formatted output.

For example, run the following code:
```
import sys
from yaml import (
    emit,
    StreamStartEvent,
    StreamEndEvent,
    DocumentStartEvent,
    DocumentEndEvent,
    MappingStartEvent,
    MappingEndEvent,
    SequenceStartEvent,
    SequenceEndEvent,
    ScalarEvent,
)

# Python object with a list of dictionaries
python_data = [
    {"name": "John Doe", "occupation": "gardener"},
    {"name": "Lucy Black", "occupation": "teacher"},
]

# The emit function takes a generator that yields events
# Define a function to produce the necessary events
def my_emitter_events(data):
    yield StreamStartEvent()
    yield DocumentStartEvent()

    # Start the root sequence
    yield SequenceStartEvent(anchor=None, tag=None, implicit=True, flow_style=None)

    for item in data:
        # For each dictionary in the list, start a mapping
        yield MappingStartEvent(anchor=None, tag=None, implicit=True, flow_style=None)

        for key, value in item.items():
            # Emit key-value pairs as scalar events
            yield ScalarEvent(
                anchor=None,
                tag=None,
                implicit=(True, False),
                value=str(key),
                style=None,
            )
            yield ScalarEvent(
                anchor=None,
                tag=None,
                implicit=(True, False),
                value=str(value),
                style=None,
            )

        # End the mapping for the current dictionary
        yield MappingEndEvent()

    # End the root sequence
    yield SequenceEndEvent()
    yield DocumentEndEvent()
    yield StreamEndEvent()


# Create a list to capture the output events
events_list = list(my_emitter_events(python_data))

print("--- Generated Events ---")
for event in events_list:
    print(event)
print("\n" + "=" * 25 + "\n")

# Emit to write to a stream
print("--- Emitted YAML ---")
stream = sys.stdout
emit(my_emitter_events(python_data), stream)
```

The above code displays the following output:
```
--- Generated Events ---
StreamStartEvent()
DocumentStartEvent()
SequenceStartEvent(anchor=None, tag=None, implicit=True)
MappingStartEvent(anchor=None, tag=None, implicit=True)
ScalarEvent(anchor=None, tag=None, implicit=(True, False), value='name')
ScalarEvent(anchor=None, tag=None, implicit=(True, False), value='John Doe')
ScalarEvent(anchor=None, tag=None, implicit=(True, False), value='occupation')
ScalarEvent(anchor=None, tag=None, implicit=(True, False), value='gardener')
MappingEndEvent()
MappingStartEvent(anchor=None, tag=None, implicit=True)
ScalarEvent(anchor=None, tag=None, implicit=(True, False), value='name')
ScalarEvent(anchor=None, tag=None, implicit=(True, False), value='Lucy Black')
ScalarEvent(anchor=None, tag=None, implicit=(True, False), value='occupation')
ScalarEvent(anchor=None, tag=None, implicit=(True, False), value='teacher')
MappingEndEvent()
SequenceEndEvent()
DocumentEndEvent()
StreamEndEvent()

=========================

--- Emitted YAML ---
- name: John Doe
  occupation: gardener
- name: Lucy Black
  occupation: teacher
```

These YAML low level functions have key advantages in real-time applications:
* **Custom data processing:** The most significant advantage is the ability to write custom logic for how YAML data is handled. Instead of letting a library automatically convert the entire document to a standard data structure like a dictionary, it is possible to process the data as a stream of events (such as `DocumentStart`, `Scalar`, `SequenceEnd`) and write custom handlers for each event type.
* **Reduced memory usage:** Processing YAML as a stream of events is ideal for very large files, as it avoids loading the entire document into memory at once. This prevents memory issues in performance-critical or memory-constrained applications.
* **Real-time data handling:** In event-driven systems like those used in IoT or log processing, low-level functions allow to react to data as it arrives. An application can begin processing a document or stream as soon as the first event is parsed, rather than waiting for the entire file to be loaded.
* **Building custom tools and libraries:** Using low-level event-based API, custom tools can be created that inspect or modify YAML documents in ways that high-level functions don't allow. This includes writing linters, validators, and formatters that work directly on the parsed node structure or event stream.
* **Security and sanitization:** With manual control on the deserialization process, one can prevent code execution attacks and other vulnerabilities that can occur with high-level functions like `yaml.load()` when parsing untrusted files.
* **Specialized formatting:** Standard dump functions provide limited control over the output style. Low-level emitters enable to manually construct the output with precise control over indentation, line breaks, and other formatting details that are important for certain applications or human readability.
* **Generating valid documents with advanced features:** Low-level APIs are necessary for generating complex YAML documents that use anchors, aliases, and custom tags, ensuring they are correctly constructed and resolved without relying on an intermediate object model. 
<br/>
