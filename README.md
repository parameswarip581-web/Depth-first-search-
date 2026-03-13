# Depth-first-search-
Practice program 
graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F'],
    'D': [],
    'E': [],
    'F': []
}
visited = []
def dfs(node):
    if node not in visited:
        print node,       visited.append(node)
        for n in graph[node]:
            dfs(n)
dfs('A')
OUTPUT:

A B D E C F
