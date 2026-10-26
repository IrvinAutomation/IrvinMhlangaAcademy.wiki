<Target Name="CopyCustomContent" AfterTargets="AfterBuild">
	<Copy SourceFiles="App.config" DestinationFiles="$(OutDir)\testhost.dll.config" />
</Target>