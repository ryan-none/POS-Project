<script lang="ts">
	// Sidebar component
</script>

<nav class="sidebar">
	<ul>
		<li><a href="/home">Home</a></li>
		<li><a href="/inventory">Inventory</a></li>
		<li><a href="/sales">Sales</a></li>
		<li><a href="/settings">Settings</a></li>
	</ul>
</nav>

<style>
.sidebar {
	width: 200px;
	background: #f4f6fa;
	padding: 24px 0;
	min-height: 100vh;
	box-shadow: 2px 0 8px rgba(0,0,0,0.04);
	position: fixed;
	left: 0;
	top: 0;
}
ul {
	list-style: none;
	padding: 0;
}
li {
	margin: 16px 0;
}
a {
	text-decoration: none;
	color: #333;
	font-weight: 500;
}
a:hover {
	color: #0077ff;
}
</style>
