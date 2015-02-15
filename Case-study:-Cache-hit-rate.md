#Cache
In computer science caches are used in various places in order to speed up the response to common queries or requests. Instead of doing a long and slow calculation or disk operation we can just grab it from memory. A good metric for how well the cache functions is the hit rate, which is the success rate of requests. This metric can be influenced by altering the cache size as well as by which requests are done. So, keeping the cache size constant can obtain a 100% hit rate if always the same request is done, but also might obtain a much lower hit rate if many different requests are done.

Unfortunately in practice we cannot control which requests are done, hence we can only adjust the size in order to increase the hit rate. Although in theory we could make the cache infinitely big, in practice we have a limited amount of space. To be more specific, we want to maintain a certain hit rate with as few space as possible.

##System design
We are going to construct a feedback control system that controls the cache size and hence tries to maintain a certain hit rate. A first hurdle is to choose an output quantity. Although a cache's output actually is the result of the request, we are only interested in whether or not this result was already in the cache. Therefore the cache's output can be modelled as a Boolean variable. The hit rate is then defined as the *trailing average number of successes over the last k requests*.

This directly gives us a second hurdle, this time a more mathematical one: *how large does k need to be*? In order to answer this question, we need to observe that (since each request results either in success or failure) requests can be regarded as Bernoulli trials. From the [classical central limit theorem](http://en.wikipedia.org/wiki/Central_limit_theorem#Classical_CLT) it follows that the standard deviation of Bernoulli trials with size *k* is approximately 0.5/√*k*. If we want to have good control, we need to know the success rate to within 5% or better, hence *k* needs to be approximately 100.





# Dit zijn voor nu *aantekeningen*!!!

#Cache hit rate

Controlled system = cache (web/database/...) with 'most recently accessed' protocol
control input: cache size
maintain a hit rate (success rate of requests) - eg. 70% of requests fulfilled
goal: keep cache as small as possible

control output:
	request => hit/miss => Boolean variable
	hit rate = 'average' #successes over k requests
		smoothing filter is used for calculating the trailing average
	size k:
		requests are Bernoulli trials
		"The uncertainty associated with estimating the success rate of Bernoulli trials from a sample of size k is approximately 0.5/sqrt(k)."
		for accurate success rate k = 100
		(central limit theorem seems to be involved???)
	smoothing filter separate or part of plant?
		1. filter in return path of control loop
		2. part of cache => hiding Boolean hit/miss
		filter has long memory (k = 100)
		filter alters dynamics of controlled system
		=> part of cache (nontrivial dynamics are bundled into 1 component
	time:
		1. requests and control actions synchronous: each resquest => new output value
		2. requests independently from control actions (multithreaded)
		choosen for 1st (since other examples are all 2nd choice)

# Deel 2
Theory of feedback systems is based on Laplace transform
express function of time t as a function of frequency s
Laplace only applies when time evolution is linear, time-invariant differential equation

Effect on input described in transfer function G(s):
	y(s) = G(s) * u(s)
Combining transfer functions (see image)

PID Controller:
	In time domain: [equation with integral and derivative]
	In frequency domain: K(s) = kp + ki/s + kd * s

If theoretical model exists, transfer function can be derived
When model is not there => measure transfer function
	* Static input/output relation:
		If input change of size x is applied, what happens to the process output (size/direction)
	* Dynamic process response
		Sudden change in input, how long does it take for the system to respond?
Measurements done in open-loop arrangement + without controller!!!

Process Characteristic
	Apply steady input value and wait until system is settled and record output
	[example graph 8.1]
	Feature of curve: process gain (local slope)
		* magnitude of process gain
		  info about size/strength of control actions i.o.t. make significant change in output
		* sign of process gain
		  info about directionality of input/output relation
		* drastic change

Process Reaction Curve (step input)
	Turn on the system and see what happens.
	Initially at rest (0 input)
	Apply sudden input, record development of output over time
	large input step => less noise
	repeat with different input amplitudes
	Results are parameters:
		* Process gain K
			Ratio between value of applied input signal and final steady-state process output
		* Time constant T
			time it takes for process to settle after disturbance
			e.g. time to reach 1-e^(-1)=0.63 of final value
		* Dead time \tau
			delay of the process

Controller (PID) tuning
Objectives:
	* Stability - the system should not blow up
		find boundaries for the parameters
		within those boundaries look for best values to get desired performance
	* Performance
		1. can the steady state have a non-zero tracking error?
			(can occur in complex control systems)
		2. is oscillation acceptable?
		3. how quickly does the system have to respond to input changes?
		4. must the system be robust to noise?

Effects on PID parameters		K(s) = kp + ki/s + kd*s
	+ kp
		+ speed
		- stability
		+ noise
	+ ki
		- speed
		- stability
		- noise
		eliminates steady-state errors
		+ oscillate
	+ kd
		+ speed
		+ stability
		++ noise

Ziegler-Nichols (step-response variant)
	set of simple heuristics to give adequate performance
	init: system (open loop without controller) at rest, then sudden setpoint change
	tangent fitted to the inflection point of the response curve (point with greatest slope)
	intersection with axes yields \tau and \lambda

Cohen-Coon
AMIGO