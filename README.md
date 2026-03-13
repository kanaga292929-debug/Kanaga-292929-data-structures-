# Simple BFS logic using Queue
def bfs(graph, start_node):
    visited = [False] * len(graph)
    queue = [start_node]
    visited[start_node] = True
    
    while queue:
        s = queue.pop(0)
        print(s, end=" ")
        for i in range(len(graph)):
            if graph[s][i] == 1 and not visited[i]:
                queue.append(i)
                visited[i] = True
# Kanaga-292929-data-structures-
