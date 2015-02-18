#Cache
In computer science caches are used in various places in order to speed up the response to common queries or requests. Instead of doing a long and slow calculation or disk operation we can just grab it from memory. A good metric for how well the cache functions is the hit rate, which is the success rate of requests. This metric can be influenced by altering the cache size as well as by which requests are done. So, keeping the cache size constant can obtain a 100% hit rate if always the same request is done, but also might obtain a much lower hit rate if many different requests are done.

Unfortunately in practice we cannot control which requests are done, hence we can only adjust the size in order to increase the hit rate. Although in theory we could make the cache infinitely big, in practice we have a limited amount of space. To be more specific, we want to maintain a certain hit rate with as few space as possible.

##System design
We are going to construct a feedback control system that controls the cache size and hence tries to maintain a certain hit rate. A first hurdle is to choose an output quantity. Although a cache's output actually is the result of the request, we are only interested in whether or not this result was already in the cache. Therefore the cache's output can be modelled as a Boolean variable. The hit rate is then defined as the *trailing average number of successes over the last k requests*.

This directly gives us a second hurdle, this time a more mathematical one: *how large does k need to be*? In order to answer this question, we need to observe that (since each request results either in success or failure) requests can be regarded as Bernoulli trials. From the [classical central limit theorem](http://en.wikipedia.org/wiki/Central_limit_theorem#Classical_CLT) it follows that the standard deviation of Bernoulli trials with size *k* is approximately 0.5/√*k*. If we want to have good control, we need to know the success rate to within 5% or better, hence *k* needs to be approximately 100.

Having solved these two issues we can now construct our feedback control system around the actual cache. To convert the Boolean results of the case into hit rates we will use a [FixedFilter](https://github.com/rvanheest/Literature-Study-Feedback-Control/wiki/Simulation-Framework#filters-and-actuators).

![Cache loop model](images/cache/Loop model.png)

The cache can now be implemented as follows:

```scala
class Cache(size: Int, demand: Long => Int, internalTime: Long = 0, cache: Map[Int, Long] = Map(), res: Boolean = false) extends Component[Double, Boolean] {

	def update(u: Double): Cache = {
		val time = internalTime + 1
		val newSize = math.max(0, math floor u)
		val item = demand(time)

		if (cache contains item) {
			val newCache = cache + (item -> time)

			new Cache(newSize toInt, demand, time, newCache, true)
		}
		else if (cache.size >= size) {
			val n = 1 + cache.size - size
			val vk = cache map { case (i, l) => (l, i) }
			val newCache = (cache /: vk.map { case (l, _) => l }.toList.sorted.take(n).map(vk(_)))(_ - _)

			new Cache(newSize.toInt, demand, time, newCache + (item -> time), false)
		}
		else {
			val newCache = cache + (item -> time)

			new Cache(newSize.toInt, demand, time, newCache, false)
		}
	}

	def action: Boolean = res

	def monitor = Map("Cache hit rate" -> action, "Cache size" -> cache.size)
}
```

##Controller settings
After having constructed the feedback system, we need to decide what kind of controller we will use. The most obvious candidate is the PID controller, which needs two or three parameters (depending on using it as a PI controller or PID controller). As discussed [previously](https://github.com/rvanheest/Literature-Study-Feedback-Control/wiki/Controllers), a PID controller is the sum of the proportional, integral and derivative control:

![PID control equation](equations/PID control.png)

The parameters of this controller (![kp](equations/kp.png), ![ki](equations/ki.png) and ![kd](equations/kd.png)) will make *the* difference between a good or bad functioning system; therefore choosing the correct values is an important task.

In order to retrieve these values, we need to take a closer look at the controlled system (the cache) first and discover what it's behavior is. First we will look at the **static process characteristics**, which determines what the size and direction of the ultimate change in the process output is when an input of a certain size is applied. When the static behavior is known, we can use its results to determine the **dynamic response**: how long does it take for the system to respond to a sudden input change? Notice that both these experiments are done in an open-loop setting and without a controller. In the case of our cache we consider the controlled system to be the cache combined with the FixedFilter.

###Static process characteristics
To measure the static process characteristics we just have to turn on the controlled system, apply a steady input value, wait until the system has settled down and record the output. We do this in the following code sample. The demand is drawn from a gaussian distribution with mean 0 and variance `demandWidth`. Then we construct the controlled system and follow the procedure described above: 

```scala
def simulation(): Observable[(Double, Double)] = {
	val demandWidth = 15
	def demand(t: Long) = math floor gaussian(0, demandWidth) toInt

	val p = new Cache(0, demand) map(if (_) 1.0 else 0.0)
	val f = new FixedFilter(100)
	staticTest(p ++ f, 150, 100, 5, 3000)
}

def gaussian(mean: Double, stdDev: Double) = new Random().nextGaussian() * stdDev + mean

def staticTest[A](initPlant: Component[Double, A], umax: Int, stepMax: Int, repeatMax: Int, tMax: Int): Observable[(Double, A)] = {
	val steps = (0 until stepMax).toObservable.observeOn(ComputationScheduler())
	val repeats = (0 until repeatMax).toObservable
	val ts = (0 until tMax).toObservable
	staticTest(initPlant, umax, steps, repeats, ts)
}

def staticTest[A](initPlant: Component[Double, A], umax: Int, steps: Observable[Int], repeats: Observable[Int], ts: Observable[Int]): Observable[(Double, A)] = {
	for {
		i <- steps
		u <- steps.size.single map { i.toDouble * umax / _ }
		plant <- repeats map { r => initPlant }
		y <- (ts map (_ => u) scan(plant))(_ update _) drop 1 map (_ action) last
	} yield (u, y)
}
```

Since we are working with some form of a stochastic process, we need to take into account that the pattern of requests might vary from time to time. Therefore we will simulate multiple scenarios of the static process characteristics with different values for `demandWidth`:

![Cache - static process characteristics](images/cache/Static process characteristics.png)

From these simulations we can derive that if we want a hit rate of 0.7, we need a cache size of about 40-70, assuming that a demandWidth of 15-35 is the most common situation.

###Dynamic response
The next step in determining the parameters of the PID controller is to conduct a step test to measure the dynamic response of the system. Performing this experiment is just a matter of turning on the system and observing what happens. First let the system be at rest initially (zero input). Then apply a sudden (preferably large) input change and record the development of the output value over time. If possible, do this a number of times in order to get a good signal-to-noise ratio.

```scala
def stepResponse[A, B](time: Observable[Long], setPoint: Long => A, plant: Component[A, B]): Observable[B] = {
	(time map setPoint scan plant)(_ update _) drop 1 map (_ action)
}
```

Doing so with the implementation of a cache will yield the following data, gathered over the course of 5 iterations.

![Dynamic response - experiment data](images/cache/Dynamic response - data.png)

####Finding the first values
The analysis of this data can be done in multiple ways. A first option is to draw a tangent through the inflection point of the data and then use the construction below to find the values for K, τ and T which we will use in a later stage.

![Tangent construction](images/Tangent construction.png)

Although there are complete books written about finding these three values and what their relation is to the parameters of a PID controller, for us it is only necessary to understand what these values mean:

* **Process gain K** is the value of the steady-state process output after all transients have disappeared. In the construction above it is denoted as the height of the asymptote of the output.
* **Time constant T** denotes the time it takes for the process to settle to a steady state. Usually in this context 'settle' is defined as about 63% of its final value.
* **Dead time τ** is the initial delay until the first input changes will begin to have any effect on the output.

Unfortunately the data is more than often not as smooth as the red curve in the construction above. Since the data drawn from the experiment with the cache contains a lot of noise, it is a difficult task to find the inflection point and draw a tangent through it. What is a tangent to noisy data, after all? But besides that, it might be possible that (even when the data is smoothened enough) there is no inflection point at all. In that case, try to imagine where the inflection point would be if it would be there, and draw the tangent there. Of course, the values won't be as precise, but as we will see later, it is all a matter of eyeballing.

A second method of finding the values for K, τ and T is to fit a model through the data. Most commonly the following model is used to describe the step response of a process like the cache:

![Simple model](equations/Simple model.png)

A little more complex model solves an issue with this simple model: it has no vanishing slope as t gets closer to τ.

![Complex model](equations/Complex model.png)

By fitting either of these models onto the data, we will find the values for K, τ and T. Notice that both models give different results, as shown in the fittings of the respective models below:

![Dynamic response - analysed](images/cache/Dynamic response - f1.png)

![Dynamic response - analysed](images/cache/Dynamic response - f2.png)

####Calculating the PID parameters
Once we have found values for K, τ and T, we can use multiple sets of tuning formulas to find the parameters of the PID controller that we need to use. It should be noted that these sets will all give different results, which may vary considerably. Altogether these methods will give us however a good indication of the *range* where the parameters possibly lie. Respectively the **Ziegler-Nichols**, **Cohen-Coon** and **AMIGO** tuning formulas are given below. For each type of controller (P, PI and PID) the parameters ![kp](equations/kp.png), ![ki](equations/ki.png) and ![kd](equations/kd.png) are specified:

![Ziegler-Nichols tuning formulas](equations/Ziegler-Nichols.png)

![Cohen-Coon tuning formulas](equations/Cohen-Coon.png)

![AMIGO tuning formulas](equations/AMIGO.png)



# Dit zijn voor nu *aantekeningen*!!!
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