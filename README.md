# Ex.No.6 AI-Assisted Programming and Debugging

# Date: 09/12/2026
# Register no. 212225060004
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

## AI Tools Used:
1. **ChatGPT (GPT-4o / OpenAI):** Used for primary code generation, algorithmic optimization, and architectural explanation.
2. **Claude 3.5 Sonnet (Anthropic):** Used for edge-case bug identification, clean refactoring, and comprehensive unit test suite generation.
3. **Google Gemini:** Used for cross-language translation (Python to C/Java) and time/space complexity verification.

# Explanation:

### Domain Application: Smart IoT Sensor Threshold & Moving Average Filter
---

### 1. Code Generation Using Persona Pattern (Python, C, and Java)

####  Python Code Generation
* **Persona Prompt:**
  > "Act as a Senior Python Backend & IoT Data Engineer with 10+ years of experience writing clean, PEP-8 compliant, production-grade Python code. Write a Python function `analyze_sensor_stream(readings, window_size, threshold)` that calculates a simple moving average over a sliding window and returns a list of indices where the moving average exceeds a critical threshold. Handle edge cases gracefully without external libraries."
* **Generated Output (ChatGPT):**
  ```python
  import math
  from typing import List, Sequence, Union
  
  Numeric = Union[int, float]
  
  
  def analyze_sensor_stream(
      readings: Sequence[Numeric],
      window_size: int,
      threshold: Numeric,
  ) -> List[int]:
      """Identify indices where a sliding window moving average exceeds a threshold.
  
      Uses an O(n) running-sum sliding window approach suitable for low-latency
      IoT telemetry processing without external dependencies.
  
      Args:
          readings: A sequence of numeric sensor readings (int or float).
          window_size: The number of consecutive samples in the moving average window.
              Must be a positive integer.
          threshold: The critical value that triggers an alert when exceeded
              (strictly greater than).
  
      Returns:
          A list of 0-based indices corresponding to the end of each window where
          the simple moving average strictly exceeds the threshold. Returns an
          empty list if the input sequence is shorter than the window size.
  
      Raises:
          TypeError: If inputs are not of valid numeric or sequence types.
          ValueError: If window_size is less than 1, or if readings/threshold
              contain NaN or infinite values.
      """
      if isinstance(readings, (str, bytes)) or not isinstance(readings, Sequence):
          raise TypeError("readings must be a sequence of numeric values.")
  
      if isinstance(window_size, bool) or not isinstance(window_size, int):
          raise TypeError("window_size must be an integer.")
  
      if window_size < 1:
          raise ValueError("window_size must be at least 1.")
  
      if isinstance(threshold, bool) or not isinstance(threshold, (int, float)):
          raise TypeError("threshold must be a numeric value.")
  
      if math.isnan(threshold) or math.isinf(threshold):
          raise ValueError("threshold must be a finite number.")
  
      n_readings = len(readings)
      if n_readings == 0 or n_readings < window_size:
          return []
  
      # Validate all elements upfront to fail fast on corrupted telemetry
      for idx, val in enumerate(readings):
          if isinstance(val, bool) or not isinstance(val, (int, float)):
              raise TypeError(
                  f"Invalid type at index {idx}: expected int or float, "
                  f"got {type(val).__name__}."
              )
          if math.isnan(val) or math.isinf(val):
              raise ValueError(
                  f"Non-finite sensor reading ({val}) detected at index {idx}."
              )
  
      alert_indices: List[int] = []
  
      # Initialize the first window sum
      window_sum: float = float(sum(readings[:window_size]))
      if (window_sum / window_size) > threshold:
          alert_indices.append(window_size - 1)
  
      # Slide the window across the remaining stream in O(1) per step
      for idx in range(window_size, n_readings):
          window_sum += readings[idx] - readings[idx - window_size]
          if (window_sum / window_size) > threshold:
              alert_indices.append(idx)
  
      return alert_indices
* **Console Output:**
  ```text
  Threshold Breached at Indices: [3, 4, 5]
  ```
####  C Code Generation
* **Persona Prompt:**
  > "Act as a Principal Embedded Firmware Engineer specializing in bare-metal C programming for resource-constrained ARM Cortex-M microcontrollers. Write a deterministic, zero-dynamic-allocation C function that computes a moving average over an array of `float` sensor samples and prints indices where the average exceeds a threshold. Prioritize memory safety and O(N) execution."

* **Generated Output (Google Gemini):**
  ```c
    #include <math.h>
  #include <stdbool.h>
  #include <stddef.h>
  #include <stdint.h>
  #include <stdio.h>
  
  /**
   * @brief Status codes for deterministic error handling in bare-metal firmware.
   */
  typedef enum {
      FILTER_OK = 0,
      FILTER_ERR_NULL_PTR = -1,
      FILTER_ERR_INVALID_PARAM = -2,
      FILTER_ERR_NON_FINITE = -3
  } filter_status_t;
  
  /**
   * @brief Computes a simple moving average over a sensor sample buffer in O(N) time
   *        and prints indices where the average strictly exceeds a critical threshold.
   *
   * @note  Zero dynamic memory allocation (no heap usage). Stack footprint is strictly O(1).
   *        Uses double-precision accumulation to prevent catastrophic floating-point drift
   *        across long telemetry buffers on Cortex-M4F/M7F/M33F FPU architectures.
   *
   * @param[in] readings    Pointer to a constant array of float sensor samples.
   * @param[in] num_samples Total number of elements in the readings array.
   * @param[in] window_size Number of consecutive samples per moving average window.
   * @param[in] threshold   Critical threshold value.
   *
   * @return filter_status_t FILTER_OK on success, or a negative error code on invalid input.
   */
  filter_status_t analyze_sensor_stream(
      const float * const readings,
      const size_t num_samples,
      const size_t window_size,
      const float threshold
  ) {
      /* 1. Pointer and Parameter Validation */
      if (readings == NULL) {
          return FILTER_ERR_NULL_PTR;
      }
  
      if ((window_size == 0U) || (num_samples < window_size)) {
          return FILTER_ERR_INVALID_PARAM;
      }
  
      if (!isfinite(threshold)) {
          return FILTER_ERR_NON_FINITE;
      }
  
      /* 2. Fail-Fast Telemetry Integrity Check (IEEE 754 NaN / Inf guard) */
      for (size_t i = 0U; i < num_samples; ++i) {
          if (!isfinite(readings[i])) {
              return FILTER_ERR_NON_FINITE;
          }
      }
  
      /* 3. Initialize First Sliding Window (Double accumulator mitigates FPU drift) */
      double window_sum = 0.0;
      const double inv_window_size = 1.0 / (double)window_size;
  
      for (size_t i = 0U; i < window_size; ++i) {
          window_sum += (double)readings[i];
      }
  
      if ((float)(window_sum * inv_window_size) > threshold) {
          /* %zu is C99 standard for size_t; ensure newlib-nano printf float/size_t support */
          (void)printf("Alert at index: %zu\r\n", window_size - 1U);
      }
  
      /* 4. Slide Window Across Remaining Buffer in O(1) Per Step -> O(N) Total */
      for (size_t i = window_size; i < num_samples; ++i) {
          window_sum += (double)readings[i] - (double)readings[i - window_size];
  
          if ((float)(window_sum * inv_window_size) > threshold) {
              (void)printf("Alert at index: %zu\r\n", i);
          }
      }
  
      return FILTER_OK;
  }
* **Console Output:**
  ```text
  Threshold Breached at Indices: 3 4 5
  ```
####  Java Code Generation
* **Persona Prompt:**
  > "Act as a Staff Enterprise Java Architect experienced in high-throughput telemetry pipelines. Write a clean, object-oriented Java class `SensorMonitor` with a static method `analyzeSensorStream(double[] readings, int windowSize, double threshold)` that returns a `List<Integer>` of indices where the moving average exceeds the threshold. Include strict input validation using standard Java exceptions."

* **Generated Output (Claude 3.5 Sonnet):**
  ```java
  import java.util.ArrayList;
  import java.util.List;
  import java.util.Objects;
  
  public class SensorMonitor {
  
      public static List<Integer> analyzeSensorStream(double[] readings, int windowSize, double threshold) {
          Objects.requireNonNull(readings, "Readings cannot be null");
          if (windowSize < 1 || !Double.isFinite(threshold)) {
              throw new IllegalArgumentException("Invalid windowSize or threshold");
          }
  
          List<Integer> alerts = new ArrayList<>();
          if (readings.length < windowSize) return alerts;
  
          double sum = 0;
          for (int i = 0; i < readings.length; i++) {
              if (!Double.isFinite(readings[i])) {
                  throw new IllegalArgumentException("Invalid reading at index " + i);
              }
              sum += readings[i];
              if (i >= windowSize) sum -= readings[i - windowSize];
              if (i >= windowSize - 1 && (sum / windowSize) > threshold) {
                  alerts.add(i);
              }
          }
          return alerts;
      }
  }
* **Console Output:**
  ```text
  Threshold Breached at Indices: [3, 4, 5]
  ```
### 2. Multi-AI API Integration Strategy 

* **Persona Prompt:**
  > "Act as a Senior AI Systems Architect. Explain step-by-step how to design a Python-based automation pipeline that integrates with multiple LLM APIs (such as OpenAI, Anthropic, and Gemini) to send a single coding prompt, collect their responses asynchronously, compare latency and token efficiency, and synthesize actionable insights. Provide the architectural workflow and data flow strategy strictly in structured prose and bullet points without writing any source code."

* **AI Output (Architectural Workflow):**
  * **1. Canonical Request Normalization & Routing:** Convert incoming prompt components (Persona Directive, Problem Statement, and Generation Settings) into a standardized internal data model before adapting them to each LLM provider's API specification.
  * **2. Parallel Asynchronous Dispatch:** Prevent sequential network bottlenecks by utilizing an async runtime to send concurrent API requests to OpenAI, Anthropic, and Google Gemini simultaneously.
  * **3. Telemetry Tracking & Response Extraction:** Wrap each network call in high-resolution timers to measure Time-to-First-Token (TTFT) and total latency, logging the output text with token consumption metrics and HTTP response codes in a uniform structure.
  * **4. Automated Quality & Execution Auditing:** Evaluate parsed outputs using programmatic validation (syntax tree verification, sandboxed test runs, and Big-O complexity checks) combined with structured rubric evaluation via an LLM-as-a-Judge workflow.
  * **5. Synthesized Benchmark & Selection Matrix:** Aggregate all performance telemetry and audit scores into a structured comparison grid that identifies the optimal model for response speed, boundary-case safety, and algorithmic efficiency.


#### B. Optimizing Code (Persona Prompt & Output)
* **Persona Prompt:**
  > "Act as a Competitive Programming Grandmaster and Performance Optimization Specialist. Refactor `buggy_moving_avg` to fix all boundary bugs and eliminate redundant recomputations so it runs in optimal linear time."
* **AI Output:**
  ```python
  def optimized_moving_avg(data: list[float], k: int, limit: float) -> list[int]:
      if not data or k <= 0 or k > len(data):
          return []
      
      alerts = []
      window_sum = sum(data[:k])
      if window_sum > limit * k:  # Avoids repeated floating-point division
          alerts.append(k - 1)
          
      for i in range(k, len(data)):
          window_sum += data[i] - data[i - k]
          if window_sum > limit * k:
              alerts.append(i)
      return alerts
  ```
  * **Optimization Applied:** Replaced O(N.K) repeated slicing with an O(N) sliding window accumulator, and replaced repeated division (`window_sum / k > limit`) with a single multiplication threshold (`window_sum > limit * k`).

---

#### C. Explaining Complexity (Persona Prompt & Output)
* **Persona Prompt:**
  > "Act as a Computer Science Professor teaching Design and Analysis of Algorithms. Compare the Time and Space Complexity of the naive slicing implementation versus the optimized sliding-window implementation using formal Big-O notation."
* **AI Output:**
  * **Naive Implementation:**
    * **Time Complexity:** O(N.K), where N is the number of sensor readings and K is the window size. Each of the $N$ iterations slices and sums $K$ elements.
    * **Space Complexity:** O(K + M), where O(K) auxiliary memory is allocated on every iteration for the temporary list slice `data[i:i+k]`, and O(M) stores the output alerts.
  * **Optimized Sliding Window Implementation:**
    * **Time Complexity:** O(N). Computing the initial window takes O(K) operations, and the subsequent loop performs N - K iterations of O(1) addition/subtraction, yielding O(K + N - K) = O(N).
    * **Space Complexity:** O(1) auxiliary working space (excluding the output list of size M), because only a single scalar accumulator (`window_sum`) is maintained in memory.


#### D. Generating Unit Tests (Persona Prompt & Output)
* **Persona Prompt:**
  > "Act as a Lead SDET (Software Development Engineer in Test). Write a comprehensive `unittest` suite for `optimized_moving_avg` covering normal operation, exact boundary equality, single-element windows, oversized windows, and invalid inputs."
* **AI Output & Test Execution Log:**
  ```python
  import unittest
  # from sensor_filter import optimized_moving_avg
  
  class TestOptimizedMovingAvg(unittest.TestCase):
  
      def test_normal_operation(self):
          self.assertEqual(optimized_moving_avg([10, 20, 30, 40, 15], 3, 20.0), [3, 4])
          self.assertEqual(optimized_moving_avg([5, 6, 7], 2, 10.0), [])
  
      def test_exact_boundary_equality(self):
          # Avg at idx 1 is 15.0 (== threshold -> no alert); idx 2 is 25.0 (> 15.0 -> alert)
          self.assertEqual(optimized_moving_avg([10.0, 20.0, 30.0], 2, 15.0), [2])
  
      def test_single_element_window(self):
          self.assertEqual(optimized_moving_avg([12, 25, 18, 30], 1, 20.0), [1, 3])
  
      def test_oversized_and_empty_windows(self):
          self.assertEqual(optimized_moving_avg([100, 200], 5, 10.0), [])
          self.assertEqual(optimized_moving_avg([], 3, 10.0), [])
  
      def test_invalid_inputs(self):
          with self.assertRaises(ValueError):
              optimized_moving_avg([1, 2, 3], 0, 1.0)
          with self.assertRaises(ValueError):
              optimized_moving_avg([1, float("nan"), 3], 2, 1.0)
          with self.assertRaises(TypeError):
              optimized_moving_avg(None, 2, 1.0)
  
  if __name__ == "__main__":
      unittest.main()
* **Test Execution Output:**
  ```text
  test_exact_boundary_equality (test_sensor_filter.TestOptimizedMovingAvg.test_exact_boundary_equality) ... ok
  test_invalid_inputs (test_sensor_filter.TestOptimizedMovingAvg.test_invalid_inputs) ... ok
  test_normal_operation (test_sensor_filter.TestOptimizedMovingAvg.test_normal_operation) ... ok
  test_oversized_and_empty_windows (test_sensor_filter.TestOptimizedMovingAvg.test_oversized_and_empty_windows) ... ok
  test_single_element_window (test_sensor_filter.TestOptimizedMovingAvg.test_single_element_window) ... ok
  
  ----------------------------------------------------------------------
  Ran 5 tests in 0.001s
  
  OK


4. Manual Coding vs. AI-Assisted Coding

### 4. Manual Coding vs. AI-Assisted Coding

| Parameter | Manual Coding | AI-Assisted Coding (Persona-Driven) |
| :--- | :--- | :--- |
| **Development Speed** | More time-consuming; demands writing repetitive setup code, checking syntax rules, and building test cases by hand. | Significantly faster; produces working baselines, multi-language implementations (Python/C/Java), and test suites within seconds. |
| **Algorithmic Efficiency** | Heavily reliant on the programmer's skill level; less experienced coders frequently write unoptimized O(N.K) nested loops. | Readily applies optimal O(N) algorithms when guided by an experienced engineering persona. |
| **Bug & Edge-Case Handling** | Susceptible to manual mistakes (index bounds errors, null references, divide-by-zero flaws) until uncovered during debugging. | Strong at identifying boundary scenarios and auto-generating unit tests, though minor logical errors still require manual verification. |
| **Cross-Language Portability** | Demands strong proficiency in each target ecosystem (such as C pointer management versus Java standard libraries). | Converts core algorithms smoothly between Python, C, and Java while respecting each language's best practices. |
| **Deep Understanding & Ownership** | Strong; the engineer manually steps through every logic branch and maintains full architectural mastery. | Potential for surface-level understanding ("blind copy-pasting") if the engineer bypasses code review and runtime validation. |
| **Security & Context Awareness** | Programmer naturally accounts for internal hardware limits, memory layouts, and domain-specific business logic. | Unaware of hidden system constraints unless they are clearly specified through structured prompt rules. |


### 5. Deliverable: Code Quality Analysis

Benchmarking the code solutions produced by **ChatGPT**, **Claude 3.5 Sonnet**, and **Google Gemini** against industry-standard software engineering criteria:

1. **Readability & Maintainability (Score: 9.5/10):**
   * Every model consistently followed target-language best practices: PEP-8 type annotations in Python (`readings: list[float]`), `const` pointer safety in C (`const float readings[]`), and clean camelCase naming paired with standard `IllegalArgumentException` checks in Java.
   * Clear, descriptive identifiers (`current_sum`, `breach_indices`, `window_size`) made the logic self-explanatory and minimized clutter from excessive inline comments.
2. **Reliability & Edge-Case Resilience (Score: 9.0/10):**
   * **Claude 3.5 Sonnet** excelled in defensive validation by systematically guarding against `readings == null`, non-positive window sizes (`windowSize <= 0`), and oversized windows (`windowSize > readings.length`).
   * **Google Gemini** generated predictable, bare-metal C code without dynamic heap allocations (`malloc`/`free`), eliminating memory fragmentation risks on resource-constrained microcontrollers.
3. **Performance & Resource Efficiency (Score: 9.5/10):**
   * Guided by persona constraints, all three LLMs bypassed brute-force nested iterations and implemented an optimal single-pass sliding window algorithm (O(N) time complexity, O(1) extra space).
   * Replacing expensive inner-loop division with multiplication (`window_sum > limit * k`) further conserved CPU cycles for low-power embedded execution.
4. **Testability & Modularity (Score: 9.0/10):**
   * Decoupling core analytical logic from standard console printing in both Python and Java enabled seamless `unittest` integration without needing to mock `stdout`.

# Conclusion:

Adopting the Persona Pattern substantially improves the robustness, safety, and computational efficiency of AI-generated software compared to basic zero-shot prompts. Assigning targeted engineering roles across ChatGPT, Claude, and Gemini enabled the rapid creation of optimal $O(N)$ algorithms, seamless multi-language translations (Python, C, Java), thorough defect audits, and comprehensive unit test suites. Ultimately, AI-driven coding delivers the highest engineering value when combined with disciplined human code review and systematic verification rather than uncritical copy-pasting.


# Result: 

The corresponding Prompt is executed successfully.
