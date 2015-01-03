## DIContainer Wiki
 DIContainer is dependency injection or inversion of control container for .NET


### Build Status
Main branch: [![Build status](https://ci.appveyor.com/api/projects/status/g19v8su54b9frk38/branch/master?svg=true)](https://ci.appveyor.com/project/chyuck/dicontainer/branch/master)


### Quick Start
[QuickStartTests.cs](https://github.com/chyuck/DIContainer/blob/master/DIContainer.Tests/QuickStartTests.cs)

####Registration and retrieving examples

    //  Creating DI container
    var container = ContainerFactory.Create();

    // Registration a class as an implementation of an interface
    container.RegisterImplementation<ISample, Sample>();

    // Retrieving registered implementation
    var instance = container.Get<ISample>();
    Assert.AreEqual(typeof (Sample), instance.GetType());

    // Registration as a singleton
    container.RegisterImplementation<ISingletonSample, SingletonSample>(Lifetime.PerContainer);
    var instance1 = container.Get<ISingletonSample>();
    var instance2 = container.Get<ISingletonSample>();
    Assert.AreSame(instance1, instance2);

    // Registration an instance of a class as an instance of an interface type
    var instanceSample = new InstanceSample();
    container.RegisterInstance<IInstanceSample>(instanceSample);
    var retrievedInstance = container.Get<IInstanceSample>();
    Assert.AreSame(instanceSample, retrievedInstance);

####Injection examples

    public interface IInjectSample
    {
        ISample SampleProperty { get; }

        IInstanceSample InstanceSampleProperty { get; }
    }

    public class InjectSample : IInjectSample
    {
        // An instance of IInstanceSample will be injected on creating InjectSample
        [Inject]
        public InjectSample(IInstanceSample instanceSample)
        {
            InstanceSampleProperty = instanceSample;
        }

        // An instance of ISample will be injected right after creating InjectSample
        [Inject]
        public ISample SampleProperty { get; set; }

        public IInstanceSample InstanceSampleProperty { get; private set; }
    }

    // Creating DI container
    var container = ContainerFactory.Create();

    // Registration of types and objects which will be injected
    container.RegisterImplementation<ISample, Sample>();
    var instanceSample = new InstanceSample();
    container.RegisterInstance<IInstanceSample>(instanceSample);

    // Creating an instance without registering in DI container
    var instanceInjectSample = container.CreateInstance<InjectSample>();
    Assert.IsNotNull(instanceInjectSample.SampleProperty);
    Assert.AreSame(instanceSample, instanceInjectSample.InstanceSampleProperty);

    // Retrieving an instance with injection
    container.RegisterImplementation<IInjectSample, InjectSample>();
    var retrievedInstanceInjectSample = container.Get<IInjectSample>();
    Assert.IsNotNull(retrievedInstanceInjectSample.SampleProperty);
    Assert.AreSame(instanceSample, retrievedInstanceInjectSample.InstanceSampleProperty);

### Complete API

#### Readonly API
[IReadOnlyContainer.cs](https://github.com/chyuck/DIContainer/blob/master/DIContainer/IReadOnlyContainer.cs)

    /// <summary>Readonly DI container</summary>
    public interface IReadOnlyContainer : IDisposable
    {
        /// <summary>Returns an instance of registered <see cref="TKey"/> type from DI container</summary>
        /// <exception cref="ContainerException">If <see cref="ContainerException"/> type is not registered</exception>
        /// <exception cref="ArgumentException">If <see cref="unknownInstances"/> has more than one instance of the same type</exception>
        TKey Get<TKey>(params object[] unknownInstances);

        /// <summary>Returns an instance of registered <see cref="keyType"/> type from DI container</summary>
        /// <exception cref="ArgumentNullException">If <see cref="keyType"/> is null</exception>
        /// <exception cref="ContainerException">If <see cref="keyType"/> type is not registered</exception> 
        /// <exception cref="ArgumentException">If <see cref="unknownInstances"/> has more than one instance of the same type</exception>
        object Get(Type keyType, params object[] unknownInstances);

        /// <summary>Checks whether <see cref="TKey"/> is registered in DI container</summary>
        bool Contains<TKey>();

        /// <summary>Checks whether <see cref="keyType"/> is registered in DI container</summary>
        /// <exception cref="ArgumentNullException">If <see cref="keyType"/> is null</exception>
        bool Contains(Type keyType);

        /// <summary>Returns all types registered in DI container</summary>
        Type[] All { get; }

        /// <summary>Checks whether DI container holds an instance of <see cref="TKey"/></summary>
        /// <exception cref="ContainerException">If <see cref="TKey"/> is not registered in DI container</exception>
        bool ContainsInstance<TKey>();

        /// <summary>Checks whether DI container holds an instance of <see cref="keyType"/></summary>
        /// <exception cref="ArgumentNullException">If <see cref="keyType"/> is null</exception>
        /// <exception cref="ContainerException">If <see cref="keyType"/> is not registered in DI container</exception>
        bool ContainsInstance(Type keyType);
        
        /// <summary>Returns all instances of registered types that DI container holds</summary>
        object[] AllInstances { get; }

        /// <summary>Create an instance of <see cref="T"/> type and injects registered types</summary>
        /// <exception cref="ContainerException">If there is ambiguous usage of <see cref="InjectAttribute"/> attribute on constructors</exception>
        /// <exception cref="ContainerException">If injected type is not registered in DI container and it is not in <see cref="unknownInstances"/></exception>
        /// <exception cref="ArgumentException">If <see cref="unknownInstances"/> has more than one instance of the same type</exception>
        T CreateInstance<T>(params object[] unknownInstances);

        /// <summary>Creates an instance of <see cref="type"/> type and injects types</summary>
        /// <exception cref="ArgumentNullException">If <see cref="type"/> is null</exception> 
        /// <exception cref="ContainerException">If there is ambiguous usage of <see cref="InjectAttribute"/> attribute on constructors</exception>
        /// <exception cref="ContainerException">If injected type is not registered in DI container and it is not in <see cref="unknownInstances"/></exception>
        /// <exception cref="ArgumentException">If <see cref="unknownInstances"/> has more than one instance of the same type</exception>
        object CreateInstance(Type type, params object[] unknownInstances);

        /// <summary>The root which is used for syncronization of threads</summary>
        object SyncRoot { get; }
    }

#### Write API
[IContainer.cs](https://github.com/chyuck/DIContainer/blob/master/DIContainer/IContainer.cs)

    /// <summary>DI container</summary>
    public interface IContainer : IReadOnlyContainer
    {
        /// <summary>Registers <see cref="TImplementation"/> type as implementation of <see cref="TKey"/></summary>
        /// <typeparam name="TKey">Registration key type</typeparam>
        /// <typeparam name="TImplementation">Implementation type of key type</typeparam>
        /// <param name="lifetime">Lifetime of object in DI container</param>
        /// <exception cref="ContainerException">If <see cref="TKey"/> type is already registered</exception>
        void RegisterImplementation<TKey, TImplementation>(Lifetime lifetime = Lifetime.PerCall)
            where TImplementation : class, TKey;

        /// <summary>Registers <see cref="implementationType"/> type as implementation of <see cref="keyType"/></summary>
        /// <param name="keyType">Registration key type</param>
        /// <param name="implementationType">Implementation type of key type</param>
        /// <param name="lifetime">Lifetime of object in DI container</param>
        /// <exception cref="ArgumentNullException">if <see cref="keyType"/> is null</exception>
        /// <exception cref="ArgumentNullException">if <see cref="implementationType"/> is null</exception>
        /// <exception cref="ContainerException">If <see cref="keyType"/> type is already registered</exception>
        void RegisterImplementation(Type keyType, Type implementationType, Lifetime lifetime = Lifetime.PerCall);

        /// <summary>Registers object of <see cref="TKey"/> type</summary>
        /// <typeparam name="TKey">Registration key type</typeparam>
        /// <param name="instance">Object of <see cref="TKey"/> type</param>
        /// <remarks>This method registers <see cref="TKey"/> type with <see cref="Lifetime.PerContainer"/> lifetime</remarks>
        /// <exception cref="ContainerException">If <see cref="TKey"/> type is already registered</exception>
        void RegisterInstance<TKey>(TKey instance)
            where TKey : class;

        /// <summary>Registers object of any type which is implementation of <see cref="keyType"/></summary>
        /// <param name="keyType">Registration key type</param>
        /// <param name="instance">Object of a type which is implementation of <see cref="keyType"/> type</param>
        /// <remarks>This method registers <see cref="instance"/> object as an implementation of <see cref="keyType"/> with <see cref="Lifetime.PerContainer"/> lifetime</remarks>
        /// <exception cref="ArgumentNullException">if <see cref="keyType"/> is null</exception>
        /// <exception cref="ArgumentNullException">if <see cref="instance"/> is null</exception>
        /// <exception cref="ContainerException">If type of <see cref="instance"/> is not derived from <see cref="keyType"/> type</exception>
        /// <exception cref="ContainerException">If <see cref="keyType"/> type is already registered</exception>
        void RegisterInstance(Type keyType, object instance);

        /// <summary>Removes registration of <see cref="TKey"/> type from DI container</summary>
        /// <typeparam name="TKey">Registration key type</typeparam>
        /// <exception cref="ContainerException">If <see cref="TKey"/> type is not registered in DI container</exception>
        void Remove<TKey>();

        /// <summary>Removes registration of <see cref="keyType"/> type from DI container</summary>
        /// <param name="keyType">Registration key type</param>
        /// <exception cref="ArgumentNullException">if <see cref="keyType"/> is null</exception>
        /// <exception cref="ContainerException">If <see cref="keyType"/> type is not registered in DI container</exception>
        void Remove(Type keyType);

        /// <summary>Removes all registrations from DI container</summary>
        /// <remarks>It does not remove registrations for <see cref="IReadOnlyContainer"/> and <see cref="IContainer"/></remarks>
        void ClearAll();

        /// <summary>Remove instance of <see cref="TKey"/> from DI container</summary>
        /// <exception cref="ContainerException">If <see cref="TKey"/> type is not registered in DI container</exception>
        /// <exception cref="ContainerException">If DI container doesn't contain an instance of <see cref="TKey"/> type</exception>
        void RemoveInstance<TKey>();

        /// <summary>Remove instance of <see cref="keyType"/> from DI container</summary>
        /// <exception cref="ArgumentNullException">if <see cref="keyType"/> is null</exception>
        /// <exception cref="ContainerException">If <see cref="keyType"/> type is not registered in DI container</exception>
        /// <exception cref="ContainerException">If DI container doesn't contain an instance of <see cref="keyType"/> type</exception>
        void RemoveInstance(Type keyType);

        /// <summary>Removes all instances that DI container holds</summary>
        void ClearAllInstances();
    }