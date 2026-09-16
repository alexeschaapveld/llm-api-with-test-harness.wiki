# Welcome to the llm-api-with-test-harness wiki! 
### As this project expands from it's initial scope. This is being used to document my thought process behind each step of the project!

### Exploring API's
Initially I wanted to understand how API's work. After some research, I chose Python combined with a locally hosted LLM. Using a local inference service gave me a controllable environment without introducing internet connectivity or third-party dependencies into the testing enviroment.

### Exploring Performance
After building the initial API, I became interested in how systems behave under increasing load. I used Locust to simulate concurrent users and measure throughput, latency, and failures as the number of users increased. The results for my hardware are listed in the README.md.

### Exploring Failure
Then I became interested in what happens when some part of the system fails. I began implementing explicit error handling for several types of failures, including client and server side errors.
For example, I implemented:
* 422 - Invalid Prompt - Nonexistent or too long prompt
* 503 - Inference Service is Unavailable
* 504 - Inference service exceeded timeout (30s)
